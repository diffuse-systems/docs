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

**The machine.** One Hyperstack VM in CANADA-1: one NVIDIA L40 (48 GB), 28 vCPU, 58 GB of RAM, 100 GB of disk, Ubuntu 24.04. The image's R570 driver was replaced by 580.196.11 (CUDA 13.0). Packages of the tag v1.6.0 (121d72d), checksums verified.

**Method.** Each client sends requests of 256 generated tokens, reasoning off, at a context of 16384. *Total* is the tokens per second of all clients together, *per client* that total divided by the clients, *TTFT p50* the median time to the first token. No request was answered 429 or 504.

**Qwen3-32B, Q4_K_M** (`Qwen/Qwen3-32B-GGUF`), llama-server on the GPU, 6 conversations:

| Clients | Total tok/s | Per client | TTFT p50 |
|---|---|---|---|
| 1 | 37.7 | 37.7 | 0.05 s |
| 3 | 85.6 | 28.5 | 0.1 s |
| 8 | 94.2 | 11.8 | 0.13 s |
| 16 | 101.9 | 6.4 | 14.4 s |

**Qwen3-14B, bf16**, vLLM 0.31.0 (**preview**), 6 conversations at a time (`--max-num-seqs 6`), with two settings added by hand that 1.6.0 now makes itself:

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

**What this does not show.** Several cards, several machines, replicas and several models at once were not measured on a GPU. The 16-client TTFT is mostly the wait for one of the 6 conversations to free; since this run, vLLM pages its KV cache and holds more.

## Fine-tuning

`diffuse-coordinator finetune qwen2.5-0.5b-instruct /var/lib/diffuse/datasets/example.jsonl` chose LoRA r=16 for 20 epochs and ran 60 steps in 18 s on de-coordinator (loss 1.83 to 0.041). The adapter was then served on de-node-2, a different machine, without any manual step, and answered 31 tokens in 3.6 s with `finish_reason: stop`.

## Network and security

- **With the host firewall on.** After `ufw` was enabled and `firewall open` run on every machine, a scan from outside the network found only SSH (22) open. Ports 7443, 7444, 7445, 7446, 8443 and the chat interface (3080) were filtered.
- **Without a host firewall.** Hetzner images ship with no active firewall. For the few minutes before we enabled one, the coordinator's ports were reachable from the Internet, and an unknown host (`93.152.209.6`) sent 49 requests with malformed credentials to the API. Every one was refused and recorded in the audit trail with its source address. **Enable a host firewall before you install.**
- **Every chat request has a name.** Two people chatting through `diffuse-chat` appear in the audit trail as two separate identities, through the chat's gateway key. A request with no identity, or with one the deployment does not know, is refused and recorded.

## Known issues in 1.3.3, with workarounds

These were found by this test. Each says what 1.4.0 changed; the workaround stays for a deployment still on 1.3.3.

1. **`--from local` lets in only the machine itself when its private address is a /32.** Hetzner Cloud gives private addresses as /32 and reaches the rest of the network through a route. Name the network instead, on the coordinator and on every node:

   **Fixed in 1.4.0:** `local` now reads the route and lets in the private network it reaches, `10.0.0.0/16` here, and `--from` naming one address warns that it lets in only that machine.

   ```bash
   sudo diffuse-coordinator firewall open --from 10.0.0.0/16
   sudo diffuse-node-agent firewall open --from 10.0.0.0/16
   ```
   A machine that is both coordinator and node needs both commands.
2. **A split model does not stop at the end of its answer.** It goes on until `max_tokens` or the request timeout. Always set `max_tokens` when a model is split, and prefer a placement where one machine holds the model.

   **Fixed in 1.4.0:** every slice that samples stops at every end-of-turn token the model declares, with the request's sampling, and a real model now gives the same answer, ending in `stop`, whole and split.

3. **Slices are assigned to machines in a fixed order, not by memory.** In a pool of very different machines, a split can be refused although it would fit if the largest slice went to the largest machine.

   **Fixed in 1.4.0:** each machine's share of the layers follows its memory, embeddings and head counted, and the biggest share goes to the biggest machine; this test's 7B over 19 and 27.5 GiB is placed.

4. **The reference backend holds weights in float32**, about twice the size of the files. Plan memory accordingly: a 7B safetensors model needs about 28 GiB for its weights.

   **Fixed in 1.4.0:** a bfloat16 file is held and computed in bfloat16 on a CPU, at its size on disk; the difference to float32 is bfloat16 rounding, measured in the release notes.

5. **One model is served at a time.**

   **Fixed in 1.4.0:** several models are served at once, as far as memory goes; one that does not fit is refused with what runs and the command that frees it, and nothing is unloaded.

6. **`diffuse-chat` next to a firewall.** Set `DIFFUSE_BASE_URL` to the coordinator's private address, and let in Docker's network, not the whole Internet:

   **Fixed in 1.4.0:** the API listens on private addresses and the loopback only, `doctor` advises letting in Docker's network and never every source, and `up` does it itself when the coordinator is on the same machine.

   ```bash
   sudo diffuse-coordinator firewall open --from 10.0.0.0/16,172.18.0.0/16
   ```
   Read the Docker network from `docker network inspect diffuse-chat_default`. Do not run `ufw allow 8443/tcp` on a machine with a public address: it opens the API to the Internet.
7. **The enterprise profile of `diffuse-chat` cannot create its service account**, so no conversation can start. `compose.enterprise.yaml` fixes registration to `false`. Until the fix ships, let it read `.env`, then run `up` again; registration closes itself afterwards:

   **Fixed in 1.4.0:** the enterprise profile takes registration from `.env`, `up` closes it once its service account exists, and `./diffuse-chat users import users.csv` creates the accounts and enrols them on the coordinator.

   ```bash
   sed -i 's/ALLOW_REGISTRATION: "false"/ALLOW_REGISTRATION: ${ALLOW_REGISTRATION:-false}/' compose.enterprise.yaml
   ./diffuse-chat up --enterprise
   ```
   Chat accounts are created with LibreChat's own tool, and their identifiers go into `users.csv`:
   ```bash
   docker exec -it diffuse-chat-librechat-1 npm run create-user
   docker exec diffuse-chat-mongo-1 mongosh LibreChat --quiet --eval 'db.users.find({},{email:1}).forEach(u=>print(u._id+","+u.email+","))'
   ```
8. **Uninstalling a node leaves its model files** in `/var/lib/diffuse-node-agent`, the `diffuse` user, and its firewall rule. Remove them by hand if you need the space.

   **Fixed in 1.4.0:** `apt remove` takes away the firewall rule and `apt purge` the model files; the `diffuse` user stays, as a Debian package's system user does.

