# vLLM engine (preview)

Since 1.5.0, safetensors models on NVIDIA GPUs can run on vLLM. **This engine
is a preview: it is built, packaged and tested against a simulated GPU, and it
has not yet been measured on a GPU.** No performance figure is published for
it. Try it on a machine you can spare, and tell us what you see.

## What you need

- The `cuda` node-agent package on the machine with the GPU, with the
  `diffuse-cuda-runtime` packages that carry its NVIDIA libraries. It carries
  vLLM 0.11.2 and the PyTorch 2.9.0 it pins, built for CUDA 12.8.
- An **NVIDIA driver of branch R570 or later** (R570, R580, R595; `nvidia-smi`
  shows it). Nothing else of CUDA is installed on the machine. Below R570 the
  agent says so when it starts and keeps vLLM off.
- A safetensors model whose architecture vLLM supports without remote code.

```bash
nvidia-smi --query-gpu=index,name,memory.total,memory.free,driver_version --format=csv
sudo apt install ./diffuse-node-agent_1.5.0_cuda_amd64.deb ./diffuse-cuda-runtime-*_1.5.0_amd64.deb
sudo diffuse-coordinator nodes
```

`nodes` shows the GPU and its memory, and the engines each machine runs with
their versions (`vllm 0.11.2`).

## Choosing the engine

```bash
sudo diffuse-coordinator model serve qwen3-8b-st --engine auto
```

| `--engine` | |
|---|---|
| `auto` (default) | GGUF on llama-server; safetensors on vLLM where a GPU with vLLM admits the model, otherwise on the reference backend |
| `vllm` | vLLM, or a refusal |
| `llama` | llama-server (GGUF) |
| `reference` | the reference backend (safetensors) |

An engine asked for explicitly is never replaced by another. When no machine
can run it, the refusal names every machine and what it lacks:

```
--engine vllm: no machine in pool gpu can run it. ws-12 has no NVIDIA GPU;
ws-14 is too small: weights 16.4 GiB + KV 2.3 GiB at context 16384 = 18.7 GiB,
above 0.90 x 12.0 GiB of VRAM on 1 GPU(s). Leave --engine at auto to let the
placement choose.
```

## How much fits

vLLM takes 90 % of the memory of each GPU it is given. A model fits when its
weights, at the precision they are stored in, plus the cache of one answer at
the context, fit in 90 % of the VRAM, on GPUs no other deployment holds. A
machine with several GPUs uses them together for one model (tensor
parallelism over 2, 4 or 8 GPUs). vLLM does not split a model over several
machines in 1.5.0.

The number of answers computed at once (the max batch) is what the rest of
that 90 % holds, at most 16, or `--max-batch`. In front of the batch is the
same fair queue as on llama-server, 32 requests by default, and a `429` with
`Retry-After` when the wait runs out or the queue is full.

## What it serves

| | On vLLM |
|---|---|
| Chat Completions, streamed or not, `n`, `logprobs`, `seed` | yes |
| Tools | Qwen 2.5 and 3, Llama 3, Mistral. Another family: `400`, `param: "tools"` |
| Reasoning (Qwen 3) | in `reasoning_content`, or dropped with `--reasoning drop` |
| `response_format` (`json_object`, `json_schema`) | yes |
| Responses API | yes, built by Diffuse over chat |
| Embeddings | models with sentence-transformers files (`modules.json`) |

## How it runs on the machine

- Started by the node agent, as its own user, on `127.0.0.1` and a port picked
  at each start, with a new key each time, kept out of the command line.
- Never with remote code from a model repository.
- **Nothing leaves the machine.** vLLM sends usage statistics to its project
  by default; the agent turns that off, and turns off every access to a model
  hub. Request contents are not logged.
- It is ready when vLLM answers its health check; until then the deployment is
  `loading`.
- If vLLM exits, it is restarted, after 2 s and then up to a minute between
  attempts. Each restart is counted in `nodes --wide` (RESTARTS) and written to
  the audit as `deployment.engine_restart`.
- `deployment rm` closes the requests in progress, asks vLLM to stop, and
  stops it outright after 30 s. The next model on those GPUs starts once
  `nvidia-smi` shows their memory free.
- An answer stops when its client disconnects, when its key is revoked, and
  when its deployment is removed.
- The audit records the engine and its version for the deployment and for
  every request.

## Not proven yet

Speed, memory use under load, and behaviour with real GPUs, drivers and
models. The [limitations](/enterprise/limitations) page lists what is known.
