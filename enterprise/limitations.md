# Limitations

What this product does not do, stated before you find out. A page like this is
cheaper for both of us than a pilot that ends in a surprise.

## It does not make one request faster

Splitting a model across machines is **pipeline parallelism**: machine one runs
layers 0 to 19, passes the hidden state to machine two, and so on. That lets you
run a model no single machine could hold. It does not divide latency by the
number of machines, and with the network hop it is slightly slower than the same
model on one machine that could hold it.

There is no tensor parallelism in this release. Multiple cards on one machine
hold more; they do not serve one request faster.

## Several models, and nothing evicted

Several models are served at once, on the same machines or on different ones,
as far as their memory goes. Nothing running is unloaded to make room: a model
that does not fit beside the others is refused, with what runs, the memory each
holds and the command that frees it. There are no priorities between models.

## The API: what is refused, and what is not kept

Every field of the OpenAI API this deployment cannot honour is refused by name,
never ignored. [The API overview](/enterprise/api/) lists what is served. Three
things are refused on purpose:

- `previous_response_id`, `conversation` and `store: true` in the Responses API:
  answering them means keeping responses, and this product keeps no content.
- The tools OpenAI runs itself (web search, file search, computer use, code
  interpreter): nothing here runs them.
- Images: no vision model is served yet.

On the reference backend (safetensors on a CPU, and every split model), tools
work with Qwen-style templates only, and structured outputs, `logprobs`, `n`
and the sampling extras are refused. GGUF models on llama.cpp have all of them.

## A request stops within one prompt batch, not instantly

A generation whose client left, whose key was revoked or whose deployment was
removed stops at the next token while it is answering, which is measured at
under two seconds. While llama.cpp is still reading a long prompt it finishes
the batch of 512 tokens it is computing first: a few seconds on a small model
on a CPU, longer on a large one.

## vLLM is a preview, and needs an NVIDIA card

vLLM serves safetensors models on NVIDIA cards, from the `cuda` agent package
(an NVIDIA driver of branch R580 or later). In 1.5.0 it is a [preview](/enterprise/vllm):
tested against a simulated GPU, not yet measured on one. It runs one model on
one machine (several GPUs of that machine together, never several machines),
and it calls tools only for the Qwen, Llama 3 and Mistral families. It listens
on a loopback port with a key, not on a unix socket: a local user who can read
the agent's environment can reach it.

It is not used on a CPU: its documentation recommends AVX-512 there, and its
published CPU build needs a newer glibc than this product supports. GGUF models
run on llama.cpp in both packages, on the card with the `cuda` package when it
holds them, on the CPU otherwise.

## A GGUF is never split

Whatever the pool size. The backend that would execute a slice loads a model
file whole and has no notion of a partial model. A GGUF too large for any single
machine is refused, and the refusal says the format is the reason rather than
suggesting more machines.

## Fine-tuning needs safetensors

A quantised file has discarded the precision a gradient step needs. Since every
catalogue entry is GGUF, fine-tuning a catalogue model is refused at creation.

## LoRA only, on one machine

A training run uses one machine: the model, its adapters and a step's
activations must fit there. LoRA pipelined over several machines is designed
and not built, so a model served split cannot be fine-tuned.

Full fine-tuning is not supported, and on a machine park it would not work: the
measured contrast is 176 MB against 30.4 GB of network per step for a 7B at
batch 4. [Fine-tuning](/enterprise/fine-tuning#why-lora-and-not-full-fine-tuning)
has the arithmetic.

Pre-training a model from scratch is not supported and is not on the roadmap.

## Text and documents only

Text in, text out, plus PDF and text file extraction. Vision is designed and
not built. Audio and video are long-term scope and nothing more.

## Linux on x86_64, and no Windows or macOS agent

**Debian 12 and 13, Ubuntu 22.04 and 24.04**, and any 64-bit Linux with glibc
2.36 or newer. All four are installed on and serve a model on every release.

This entry used to say "Debian 12 only, today", because the agent's ML wheels
are compiled against one Python ABI and the package demanded python 3.11
exactly. The package carries its own interpreter now, so it installs on a
machine with no Python at all, and the limitation is gone. It is left here
rather than deleted because older notes and older quotes still say Debian 12,
and somebody comparing the two deserves to know which is current.

What remains: **a CPU with AVX2** on every machine that serves a GGUF model,
which is Intel Haswell (2013) or AMD Excavator (2015) and newer. The package
refuses to install below that and names the missing instruction. Some Pentium
and Celeron parts sold well after 2013 have AVX2 switched off.

RPM packaging for RHEL and SUSE is built but not published. There is no Windows
or macOS agent.

## Performance figures only where measured

[Measured on real machines](/enterprise/measured) has what was measured, on
hardware named on the page, with its conditions. Throughput depends on the
model, the quantisation, the context, the accelerator, the number of people at
once and the network between machines; nothing else on this site is a figure.

## Not a multi-tenant boundary

A deployment is one organisation. Roles separate people inside it who are
broadly trusted; they are not a sandbox between mutually hostile tenants.

## No confidential computing

Weights and activations are in ordinary memory on ordinary machines. Somebody
with root on a node can read what that node is processing. Physical and
administrative control of the machines is the boundary, and it is the boundary
this product assumes you already have.

## Availability windows are recorded, not enforced

A pool offered only between 19:00 and 07:00 is respected when a training job is
placed, and a job longer than the window is refused with the window. Nothing
stops a machine being used outside it, and nothing suspends work at the boundary.

## What a compromised coordinator costs

It holds the enrolment authority, so whoever holds it can mint node identities.
This is why the root key is copied offline and deleted on day one: the blast
radius stops at enrolment rather than reaching the deployment's own identity.

## Things that are planned

A drain for rolling restarts. Replicas of a slice for availability. RPM
packaging. Vision. Keeping responses for `previous_response_id`, which is an
open decision. None of these are in this release, and none of them are dates.
