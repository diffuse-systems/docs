# Measured on real machines

On 8 October 2026 we installed Diffuse Enterprise 1.3.3 on three rented cloud servers, from the public packages and with this documentation as the only guide, the way a customer would. This page lists what we measured and under which conditions. A number that is not on this page, or not on [What has been verified](./verified), is not a claim. The numbers are 1.3.3's and were not measured again for 1.4.0.

## The machines

Three Hetzner Cloud servers in Nuremberg (`nbg1`), joined by a Hetzner private network (`10.0.0.0/16`), each with a public address. No GPU anywhere.

| Machine | Role | Hetzner type | vCPU | RAM (as `nodes` reports it) | System |
|---|---|---|---|---|---|
| de-coordinator | coordinator and node | CPX52 | 12, shared | 22.9 GiB | Debian 12 |
| de-node-1 | node | CX33 | 4, shared | 7.6 GiB | Ubuntu 24.04 |
| de-node-2 | node | CCX33 | 8, dedicated | 30.6 GiB | Ubuntu 24.04 |

The three sizes differ on purpose: an organisation's machines rarely match.

## Throughput

**Method.** One request at a time to `/v1/chat/completions`, same prompt, `max_tokens` fixed, timed with `time curl` on the coordinator. Throughput is `completion_tokens` divided by wall-clock time, so it includes reading the prompt and the trip through the API. For Qwen3, the tokens include the model's reasoning (`<think>`), as in any OpenAI-compatible API.

| Model | Backend | Placement | Tokens | Time | Tokens/s | Runs |
|---|---|---|---|---|---|---|
| qwen3:14b, Q4_K_M | fast (llama.cpp) | whole, de-coordinator (CPX52) | 300 | 45.9 s, 45.4 s, 46.4 s | **6.5** (median) | 3 |
| qwen3:14b, Q4_K_M | fast | whole, de-node-2 (CCX33), first request after loading | 300 | 64.2 s | 4.7 | 1 |
| qwen3:4b, Q4_K_M | fast | whole, de-node-2 (CCX33) | 719 | 48.0 s | 15.0 | 1 |
| Qwen2.5-3B-Instruct, safetensors | reference (PyTorch) | whole, de-node-2 (CCX33) | 100 | 52.4 s | 1.91 | 1 |
| Qwen2.5-3B-Instruct, safetensors | reference | split, de-coordinator + de-node-2 | 100 | 54.2 s | 1.85 | 1 |

Through the chat interface, with two people asking different questions of qwen3:14b on de-coordinator, the audit trail recorded 805 tokens in 125.9 s (6.4 tokens/s) and 1,904 tokens in 316.2 s (6.0 tokens/s). Longer answers are slightly slower per token.

**What this shows.**

- A 14-billion-parameter model answers at about reading speed on an ordinary 12-vCPU server, without a GPU.
- On the reference backend, splitting the 3B model across two machines over a real network cost about 3% in one run each. This is not a measurement of the fast backend, which does not split GGUF files.
- The reference backend is several times slower than the fast backend. When one machine can hold the model, serve its GGUF build.

**What this does not show.** Several users at the same time, GPUs, and models larger than one machine on the fast backend were not measured.

## On a GPU (1.6.0)

On 25 November 2026 we installed Diffuse Enterprise 1.6.0 on one rented GPU machine with `sudo apt install ./*.deb`, enrolled the machine on itself, and loaded it from the same machine with the load script of the packages.

**The machine.** One Hyperstack VM in CANADA-1: one NVIDIA L40 (48 GB), 28 vCPU, 58 GB of RAM, 100 GB of disk, Ubuntu 24.04. The image's R570 driver was replaced by 580.196.11 (CUDA 13.0). Packages of 1.6.0 built from commit 121d72d, before the release, checksums verified.

**Method.** Each client sends requests of 256 generated tokens, reasoning off, at a context of 16384. *Total* is the tokens per second of all clients together, *per client* that total divided by the clients, *TTFT p50* the median time to the first token. No request was answered 429 or 504.

**Qwen3-32B, Q4_K_M** (`Qwen/Qwen3-32B-GGUF`), llama-server on the GPU, 6 conversations:

| Clients | Total tok/s | Per client | TTFT p50 |
|---|---|---|---|
| 1 | 37.7 | 37.7 | 0.05 s |
| 3 | 85.6 | 28.5 | 0.1 s |
| 8 | 94.2 | 11.8 | 0.13 s |
| 16 | 101.9 | 6.4 | 14.4 s |

**Qwen3-14B, bf16**, vLLM 0.31.0, 6 conversations at a time (`--max-num-seqs 6`):

| Clients | Total tok/s | Per client | TTFT p50 |
|---|---|---|---|
| 1 | 28.9 | 28.9 | 0.06 s |
| 3 | 83.4 | 27.8 | 0.1 s |
| 8 | 111.2 | 13.9 | 0.11 s |
| 16 | 148.1 | 9.3 | 9.3 s |

**Qwen3.8-27B, UD-Q4_K_M** (`unsloth/Qwen3.8-27B-GGUF`, 15.4 GiB, architecture qwen35), llama-server on the GPU:

| Clients | Total tok/s | Per client | TTFT p50 |
|---|---|---|---|
| 1 | 41.3 | 41.3 | 0.26 s |
| 3 | 100.2 | 33.4 | 0.53 s |
| 8 | 111.5 | 13.9 | 1.04 s |
| 16 | 131.9 | 8.2 | 12.1 s |

**What this does not show.** Several cards, several machines, replicas and several models at once were not measured on a GPU. The 16-client TTFT is mostly the wait for one of the 6 conversations to free.

## Fine-tuning

`diffuse-coordinator finetune qwen2.5-0.5b-instruct /var/lib/diffuse/datasets/example.jsonl` chose LoRA r=16 for 20 epochs and ran 60 steps in 18 s on de-coordinator (loss 1.83 to 0.041). The adapter was then served on de-node-2, a different machine, without any manual step, and answered 31 tokens in 3.6 s with `finish_reason: stop`.

## Network and security

- **With the host firewall on.** After `ufw` was enabled and `firewall open` run on every machine, a scan from outside the network found only SSH (22) open. Ports 7443, 7444, 7445, 7446, 8443 and the chat interface (3080) were filtered.
- **Without a host firewall.** Hetzner images ship with no active firewall. For the few minutes before we enabled one, the coordinator's ports were reachable from the Internet, and an unknown host (`93.152.209.6`) sent 49 requests with malformed credentials to the API. Every one was refused and recorded in the audit trail with its source address. **Enable a host firewall before you install.**
- **Every chat request has a name.** Two people chatting through `diffuse-chat` appear in the audit trail as two separate identities, through the chat's gateway key. A request with no identity, or with one the deployment does not know, is refused and recorded.
