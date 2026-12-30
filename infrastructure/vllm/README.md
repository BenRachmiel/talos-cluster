# vLLM (GPU inference)

OpenAI-compatible LLM serving on two RTX A5000s (node `talos-3sa-exn`, 24 GB VRAM each).

## How the GPU gets here

The driver and container runtime are provided by **Talos system extensions**, not
by any in-cluster driver DaemonSet:

- `siderolabs/nvidia-open-gpu-kernel-modules` + `siderolabs/nvidia-container-toolkit`
  are baked into the node's Image Factory schematic (see `talos/gpu-worker.patch.yaml`).
- The toolkit registers an `nvidia` containerd runtime → `RuntimeClass/nvidia`
  (`infrastructure/nvidia-runtime/`).
- `apps/nvidia-device-plugin/` advertises `nvidia.com/gpu`, so pods can request a GPU.

vLLM pods therefore just need `runtimeClassName: nvidia` + a `nvidia.com/gpu: 2`
limit (both set in `deployment.yaml`).

## Changing the model

Edit `MODEL` (and `MAX_MODEL_LEN` if needed) in `deployment.yaml`. Any HuggingFace
repo id works. Weights are cached on the `vllm-model-cache` PVC (nvme rbd), so a
model is only downloaded once. Keep the model inside 48 GB of VRAM; for anything
large that means a 4-bit (AWQ/GPTQ) build.

The startup log line `GPU KV cache size: N tokens` is the context pool shared by
all requests. `MAX_MODEL_LEN` must fit in it.

### Gated models (Llama, etc.)

Create an `HF_TOKEN` secret (via external-secrets, matching the pattern in
`infrastructure/slskd/external-secret.yaml`) and add to the container env:

```yaml
- name: HF_TOKEN
  valueFrom:
    secretKeyRef: { name: vllm-hf-token, key: token }
```

## Access

**Internal-only — there is no public HTTPRoute.** vLLM has no auth of its own, so
`networkpolicy.yaml` lets only the LiteLLM gateway (`infrastructure/litellm/`) reach
`http://vllm.vllm.svc.cluster.local:8000/v1`. LiteLLM holds the API keys and is the
only externally exposed endpoint. Do not add a public route here; add virtual
keys in LiteLLM instead.

## Test (in-cluster)

```bash
kubectl -n vllm exec deploy/vllm -- \
  curl -s http://localhost:8000/v1/models | jq
# GPU in use:
kubectl -n vllm exec deploy/vllm -- nvidia-smi
```

External callers go through LiteLLM — see `infrastructure/litellm/README.md`.
