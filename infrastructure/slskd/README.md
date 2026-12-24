# slskd

[slskd](https://github.com/slskd/slskd) — Soulseek client with a REST API, deployed
into the **`rig`** namespace so it mounts the existing `rig-music` PVC (cephfs RWX)
and shares the same library that rig/preamp/gain use. Downloads land in
`/music/_slskd`; preamp indexes them like any other library content.

Web UI: `https://slskd.k8s.benrachmiel.org` (behind oauth2-proxy → dex SSO).

## Why it lives in the `rig` namespace

cephfs PVCs are namespace-scoped. To share the *same files* as rig (not a fresh
empty subvolume) slskd must run in `rig` and mount `rig-music` directly. It is
deployed as raw manifests (infra ApplicationSet) rather than folded into the rig
umbrella Helm chart, so it can iterate without a rig-system release cycle.

## Auth

slskd has **no OIDC**. Its native web auth is therefore disabled
(`web.authentication.disabled: true`) and the only auth boundary reachable from the
internet is `oauth2-proxy` → dex (GitHub-org SSO), mirroring the sonarqube pattern.
In-cluster the API is unauthenticated, and `networkpolicy.yaml` limits it to
`oauth2-proxy` and `alloy-metrics` (the metrics scraper); the future gain→slskd REST
integration calls the `slskd` Service directly, so its pod must be added there. The
web port doesn't listen on the tailnet address; for direct access use
`kubectl -n rig port-forward deploy/slskd 5030`. If explicit API auth is wanted later,
switch slskd to `web.authentication.api_keys` and add a `/api` skip-auth-route on the
proxy.

## Metrics

`/metrics` is on the web port, scraped by a dedicated job in
`apps/alloy-metrics/values.yaml` that keeps only `slskd_*`. Dashboard: `slskd` in
Grafana (`infrastructure/monitoring/dashboards/slskd.yaml`).

## Keeping uploads working

- **Rescan after changing many files** (retagging, adding lyrics): start a share scan in
  the web UI. Until the daily rescan, slskd offers the old file sizes, and uploads of
  changed files can fail.
- **One client per Soulseek account.** Logging in elsewhere with the same account kicks
  slskd off ("Kicked from server" in the log), and it doesn't reliably reconnect.
- **Changing share options forces a full scan at startup.** slskd is offline for about
  3 minutes; the startup probe allows 15.

## Required vault keys

Populate these in Vault before sync (External Secrets pulls them via the `vault`
ClusterSecretStore):

| Vault path        | Property        | Value                                                        |
|-------------------|-----------------|-------------------------------------------------------------|
| `slskd/oauth`     | `client-secret` | Random; **must equal** `dex/clients.slskd`                   |
| `slskd/oauth`     | `cookie-secret` | 32-byte base64 for oauth2-proxy (`openssl rand -base64 32`)  |
| `slskd/soulseek`  | `username`      | Your Soulseek network username                              |
| `slskd/soulseek`  | `password`      | Your Soulseek network password                              |
| `slskd/tailscale` | `authkey`       | Reusable, non-ephemeral Tailscale auth key (P2P sidecar)    |
| `dex/clients`     | `slskd`         | Same value as `slskd/oauth.client-secret`                   |

dex must reload the new `slskd` staticClient (it reads `SLSKD_CLIENT_SECRET` from
`dex-secrets`) — restart the dex deployment after the secret lands if it doesn't
pick it up automatically.

## P2P serving (others downloading from you)

The home line is **CGNAT**, so the `proxy-cloud` VPS holds the only public IP.
Two facts make seeding non-trivial:

1. The VPS edge does **TLS-SNI passthrough**, which can't carry Soulseek's raw TCP.
2. Soulseek advertises the **source IP of slskd's outbound** connection to the
   server. The cluster egresses via the home ISP, so without intervention peers
   are told the home IP while inbound is on the VPS IP → permanent "firewalled".

The fix makes **both directions share the VPS public IP**, scoped to the slskd
pod (never the whole cluster — that would reroute all cluster egress through one
VPS hop):

- **Egress** — a **Tailscale sidecar** in the pod (kernel mode, `NET_ADMIN`,
  `/dev/net/tun`) uses `proxy-cloud` as its **exit node**, so slskd's Soulseek
  traffic leaves from the VPS public IP.
- **Ingress** — an **Envoy TCP forward** on the VPS (`VPS:50300 → slskd-p2p
  tailnet IP:50300`) carries peer connections back in over the tailnet. This
  reuses the existing Envoy dataplane rather than kernel DNAT.
- **Carve-out** — the `ts-routes` sidecar re-pins RFC1918 (`10/8`, `172.16/12`,
  `192.168/16`) to `eth0` at a higher priority than tailscale's exit-node rules,
  so *only public* traffic uses the exit node. Cluster networking (kubelet
  probes, oauth2-proxy → slskd, future gain → slskd) stays local and symmetric.

Both sidecars are native sidecars (`initContainers` with `restartPolicy: Always`),
so slskd starts only once public traffic routes through the exit node. If
`proxy-cloud` can't be used at pod start, slskd (web UI included) waits for it.

Because the pod egresses through the exit node, it uses **public DNS**
(`dnsConfig` → 1.1.1.1); it needs no in-cluster name resolution.

### VPS-side (in the `tofu-oci` repo — deploy after the cluster side)

`hosts/proxy-cloud/proxy.nix` and `main.tf` already carry the changes:

- `services.tailscale.useRoutingFeatures = "both"` + `--advertise-exit-node`
  (enables ip_forward + exit-node masquerade — the one place this edge does NAT).
- An Envoy `forwards` entry `slskd_p2p` (`tcp 50300 → slskdP2p`). **`slskdP2p` is
  a placeholder** — set it to the sidecar's real tailnet IP (below), then rebuild.
- `50300/tcp` added to the OCI NSG (`main.tf`) and the host firewall.

### Bring-up order

1. Populate Vault (see table above) incl. `slskd/tailscale.authkey` — a
   **reusable, non-ephemeral** key so the sidecar keeps a **stable tailnet IP**.
2. Sync this app; the pod joins the tailnet as `slskd-p2p`.
3. On the VPS, `tailscale status | grep slskd-p2p` → copy its `100.x` IP into
   `slskdP2p` in `proxy.nix`.
4. `tofu apply` (opens NSG 50300) and `nixos-rebuild switch --target-host` the
   VPS (advertises exit node, adds the Envoy forward, opens the host firewall).
5. Approve `proxy-cloud` as an exit node in the tailnet admin console (or via an
   `autoApprovers` ACL keyed on the auth-key tag).
6. In the slskd web UI, confirm status flips from **firewalled** to **connected**.

Keep the advertised public port == slskd `listen_port` (50300); slskd has no
separate "advertised port" override.
