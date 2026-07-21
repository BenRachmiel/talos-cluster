# LiteLLM (authenticated LLM gateway)

The public, token-gated front door to the GPU. LiteLLM speaks the OpenAI API, so
any OpenAI-compatible client works; it enforces a **bearer virtual key** on every
request and proxies to the in-cluster vLLM. vLLM itself has **no public route** —
this is the only externally reachable GPU endpoint.

```
client ──Bearer sk-...──▶ litellm.k8s.benrachmiel.org ──▶ vllm (ClusterIP) ──▶ A5000
                              │
                              └── litellm-db (CNPG Postgres): keys, teams, usage
```

## One-time setup: vault secrets

External-secrets pulls these from the `vault` ClusterSecretStore. Populate before
first sync:

| Vault path | Properties |
|---|---|
| `litellm/database` | `username`, `password` (URL-safe — goes into DATABASE_URL) |
| `litellm/proxy` | `master-key` (`sk-…`, admin), `ui-username`, `ui-password`, `salt-key` (stable) |

Generate keys with e.g. `openssl rand -hex 32` (prefix the master key with `sk-`).
The `salt-key` encrypts model credentials stored in the DB — **set it once**;
changing it later orphans stored secrets.

## Admin UI

Browse to `https://litellm.k8s.benrachmiel.org/ui` and log in with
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
  -d '{"model":"qwen2.5-7b-instruct","messages":[{"role":"user","content":"hi"}]}' | jq
```

OpenAI SDK: set `base_url=https://litellm.k8s.benrachmiel.org/v1`, `api_key=sk-YOURKEY`,
`model=qwen2.5-7b-instruct`.

## Adding models

The vLLM backend is seeded in `configmap.yaml`. To serve a different/extra model,
either add it there (model_name → `hosted_vllm/<hf-id>` + the vLLM `api_base`) and
make sure vLLM serves it, or add it live through the UI.

## Optional: SSO for the UI

LiteLLM supports OIDC SSO — it can be wired to the cluster Keycloak/Dex so the UI
uses your existing identity provider instead of the static `ui-username/password`.
Not enabled here; add the OIDC env (`GENERIC_CLIENT_ID`, etc.) if wanted.
