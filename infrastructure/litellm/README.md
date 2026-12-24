# LiteLLM (authenticated LLM gateway)

The public, token-gated front door to the GPU. LiteLLM speaks the OpenAI API, so
any OpenAI-compatible client works; it enforces a **bearer virtual key** on every
request and proxies to the in-cluster vLLM. vLLM itself has **no public route** —
this is the only externally reachable GPU endpoint.

```
client ──Bearer sk-...──▶ litellm.k8s.benrachmiel.org/v1 ──▶ vllm (ClusterIP) ──▶ A5000
                              │
                              └── litellm-db (CNPG Postgres): keys, teams, usage
browser ──dex SSO───────▶ everything else (/ui, /key, …)
```

## One-time setup: vault secrets

External-secrets pulls these from the `vault` ClusterSecretStore. Populate before
first sync:

| Vault path | Properties |
|---|---|
| `litellm/database` | `username`, `password` (URL-safe — goes into DATABASE_URL) |
| `litellm/oauth` | `client-secret` (same as `litellm` in `dex/clients`), `cookie-secret` (32 characters) |
| `litellm/proxy` | `master-key` (`sk-…`, admin), `ui-username`, `ui-password`, `salt-key` (stable) |

Generate keys with e.g. `openssl rand -hex 32` (prefix the master key with `sk-`).
The `salt-key` encrypts model credentials stored in the DB — **set it once**;
changing it later orphans stored secrets.

## Admin UI

Browse to `https://litellm.k8s.benrachmiel.org/ui`, sign in with dex, then log in with
`ui-username` / `ui-password`. From there you can:

- **Create / revoke virtual keys** (per person or app) — this is how you "give
  someone the token." Each key can be scoped to specific models.
- Set **rate limits** (RPM/TPM) and **spend budgets** per key/team/user.
- View **usage & spend** dashboards.
- Add more model backends (persisted in the DB via `store_model_in_db`).

The **master key** (`litellm/proxy` → `master-key`) is full admin — keep it
secret and hand out virtual keys instead.

## Using it

```bash
# List models (any valid key)
curl -s https://litellm.k8s.benrachmiel.org/v1/models \
  -H "Authorization: Bearer sk-YOURKEY" | jq

# Chat
curl -s https://litellm.k8s.benrachmiel.org/v1/chat/completions \
  -H "Authorization: Bearer sk-YOURKEY" -H 'content-type: application/json' \
  -d '{"model":"qwen3.6-35b","messages":[{"role":"user","content":"hi"}]}' | jq
```

OpenAI SDK: set `base_url=https://litellm.k8s.benrachmiel.org/v1`, `api_key=sk-YOURKEY`,
`model=qwen3.6-35b`.

## Adding models

The vLLM backend is seeded in `configmap.yaml`. To serve a different/extra model,
either add it there (model_name → `hosted_vllm/<hf-id>` + the vLLM `api_base`) and
make sure vLLM serves it, or add it live through the UI.

## What is public

Only `/v1` skips dex (`httproute.yaml`), so clients need the `/v1` in their base URL.
The management API (`/key`, `/user`, …) accepts the master key, so it sits behind dex
with the UI. Scripts that manage keys run in-cluster against `litellm.litellm.svc:4000`.
