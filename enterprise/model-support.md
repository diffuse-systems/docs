# Model support

Which models run, which are split across machines, and which are refused. This
is the page to read before choosing a model, and the rules on it are the ones
the product actually enforces rather than a statement of intent.

## The short answer

```
Is the model a GGUF file?

  YES ──> llama.cpp runs it, whole, on one machine that holds it.
          Whatever architecture llama.cpp computes. Never split.

  NO, safetensors ──> Is its architecture one this build is proven on?

          NO  ──> refused, by name, before a machine fetches it;
                  its GGUF build is served whole
          YES ──> whole on one machine that holds it, or, when none
                  does and you allow it, split by layer across machines
```

Everything that is served can also be fine-tuned and distilled, with the
restrictions noted under [fine-tuning](#what-fine-tuning-and-distillation-need).

## Three engines, three rules

**A GGUF file** is computed by llama.cpp's server, whole on one machine, with
several answers at once (see [engines and concurrency](/enterprise/engines)). Which architectures it computes is llama.cpp's list, and the catalogue
entries are the ones this build verified by asking each a question it cannot
answer by luck.

**A safetensors model on an NVIDIA card**, with the `cuda` agent package, is
computed by vLLM when it fits in the card's memory, for the architectures vLLM
supports. Tools work for Qwen 2.5, Qwen 3, Granite and Phi 4 mini; vLLM's
reasoning parser separates Qwen 3's and Granite's reasoning.

**Any other safetensors model** is computed by the reference backend, which is
what can hold part of a model, and **only for architectures it has been proven
on**:

| Dense | Mixture of experts |
|---|---|
| `llama`, `mistral`, `qwen2`, `qwen3`, `gemma`, `gemma2`, `cohere`, `granite`, `olmo`, `olmo2`, `stablelm`, `starcoder2`, `phi3`, `smollm3` | `mixtral`, `qwen2_moe`, `qwen3_moe`, `granitemoe`, `olmoe`, `gpt_oss` |

The name is `model_type` in the model's `config.json`. **Proven** means this:
a model of each family, computed by the product whole, cut in two and cut in
three, gives the logits transformers' own code gives, to float32 rounding, at
every step of a prompt longer than its sliding window and of the decoding after
it. That comparison is a test the product carries, and the package build runs
it again with the libraries it ships and refuses to build if one family
disagrees.

**Any other architecture is refused** for serving, for evaluation, as a
distillation's teacher, and as its student when the run ends by evaluating it
(`--eval-suite`), with its name and the verified list, rather than computed and
possibly wrong. Its GGUF build is served whole. It can still be fine-tuned, and
be a student without `--eval-suite`: transformers' own code does the training.

::: warning Corrected in 1.3.3
Until 1.3.3 the list was longer, and five of its families were computed
**wrongly** on the reference backend, whole and split, with no warning: Granite,
Granite MoE, Gemma, Gemma 2 and Cohere. Each applies a scaling outside its
layers that the product's slice left out, and a real Granite answered fluent
nonsense. They are correct and proven since 1.3.3; answers, evaluation scores
and distillation labels produced with them on the reference backend before it
should be produced again. GGUF builds, on llama.cpp, were not affected.
:::

## Splitting across machines

When no single machine can hold the model, and you allow it with
`--allow-split`, the coordinator cuts it into slices, one per machine, connected
as a pipeline. `--nodes N --allow-split` asks for a pipeline across exactly N
machines even when one would hold it; `--nodes N` alone is refused, naming the
missing flag.

**Each machine gets a share in proportion to its memory**, the embeddings and
the output head counted, and the biggest slice goes to the machine with the
most. On 19 GiB and 27.5 GiB, a 7B in float32 is cut about 41 to 59.
`model list` shows `whole_only` in its SPLIT column for every GGUF.

A model that one machine holds goes to the fastest machine that holds it: the
one measured fastest when the machines have served before, otherwise the one
with the most cores, then the most free memory. The placement reason says
which, and why.

**A GGUF file is never split, on any number of machines.** The reason is
mechanical rather than a policy: llama.cpp loads a model file as a whole, and a
slice of a GGUF is not a GGUF. Asked to split one, the product refuses with the
format as the reason, first and alone. If you need that model across a pool,
take the publisher's safetensors instead.

**A safetensors model splits if its architecture is on the list above**, dense
or mixture of experts. A layer boundary is a clean cut for all of them: nothing
crosses it but the hidden state, and a mixture of experts keeps all of a layer's
experts on one machine, since the router runs inside the layer that owns it.
Hybrid stacks that interleave state-space layers with attention are not on the
list: a boundary that carries recurrent state is not a boundary.

## What happens when a model is refused

Never silently, and never after the download. The check runs against the
publisher's own metadata before the first byte is fetched, and the message
carries what was wrong, both relevant numbers, and what to do instead. A
refusal for memory looks like this:

```
phi4:14b needs 11.8 GB free to serve and the largest machine here has 4.2 GB.
Nothing was downloaded, so nothing was spent finding this out.

Options:
  • a smaller size, from `model list --available`
  • free memory on a node, or enrol one that has it
  • fetch it anyway and let placement decide against the real file
```

There is no flag that overrides a safety check by pretending the arithmetic is
different. The last option exists because a measured figure can be wrong for
unusual hardware, and it fetches the file so the coordinator can decide against
the real thing rather than against an estimate.

## Where models come from

Two routes, and they are equally supported.

**A built-in catalogue** of models this build knows by name. Every entry points
at the model publisher's own repository on Hugging Face, never a third party's
conversion, and every entry was downloaded, checked against its digest, loaded
by the backend the node package ships and **made to answer correctly** before it
was written down: "What is the capital of France?" must answer Paris. Generating
tokens is not enough, since a model computed wrongly generates fluent nonsense. The catalogue is compiled
into the binary, so `model list --available` works on a machine with no route
out.

**Your own files.** `model import --from <path>` takes a directory or a file you
already have, with the checks, the tensor index and the provenance record a
download gets. What it does not get is the catalogue's test that the model
answers correctly: ask it a question you know the answer to. An air-gapped site
uses this path exclusively, and a model whose licence you accepted yourself
arrives this way.

**The licence** is the one the file states (`general.license` in a GGUF);
otherwise, for a catalogue entry, the one its repository states; otherwise
`model list` says `unknown`, because nobody stated one.

Neither route makes the product fetch a URL a caller chose. The coordinator
resolves a catalogue name against its own compiled-in table, which is what makes
it acceptable for the machine holding a deployment's certificate authority to
fetch anything at all.

## What fine-tuning and distillation need

Everything that serves can be trained on, with one restriction that follows from
the file format rather than from the feature.

**Fine-tuning needs safetensors.** A quantised file has discarded the precision a
gradient step needs and carries no optimizer state; there is nothing there to
train, on any machine. Since every catalogue entry is GGUF, fine-tuning a
catalogue model is refused at creation, before a node fetches anything, with the
two ways to get trainable weights.

**Distillation is split in two.** The student is trained, so it needs
safetensors. The teacher is only read, so a quantised teacher is a legitimate
and often sensible choice: it is the larger of the two and the one you would
rather not hold in full precision.

## Accelerators

| | |
|---|---|
| CPU | supported; the reference backend computes a bfloat16 or float16 file in bfloat16, at its size on disk, and a float32 file in float32. Measured against float32: half the memory, 1.5 to 1.8 times faster, the same most likely next token, greedy text that can part after a dozen tokens. `DIFFUSE_DTYPE=f32` on a node restores float32 there |
| NVIDIA, whole model in VRAM | supported: vLLM for safetensors with the `cuda` package, the reference backend otherwise. GGUF models on llama.cpp's server, built for CUDA in the `cuda` package, when the card holds them |
| NVIDIA, partial offload | supported on the in-process llama.cpp backend of agents before 1.5.0; on 1.5.0 a GGUF runs on the CPU |
| Mixed CPU and GPU pipelines | supported; a pool of unlike machines is the case this product was built for |
| Multiple cards on one machine | supported for holding a larger model; a request is served by one card at a time, since there is no tensor parallelism in this release |

That last row is worth reading twice: more cards hold more, they do not make one
request faster.

::: tip Performance figures
[Measured on real machines](/enterprise/measured) has the figures that were
measured, with the hardware and the conditions. None appear anywhere else.
:::

## Summary table

| Situation | Result |
|---|---|
| GGUF, fits on one machine | **Runs**, whole, on llama.cpp, several answers in one batch |
| GGUF embedding model (`qwen3-embedding:0.6b`) | **Runs** on llama.cpp, for `/v1/embeddings` only |
| Safetensors on an NVIDIA card, `cuda` package, fits in VRAM | **Runs** on vLLM |
| GGUF, too large for any machine, or asked to split | **Refused**, the format given as the reason |
| Safetensors, a proven architecture, fits on one machine | **Runs**, whole |
| Safetensors, a proven architecture, too large, `--allow-split` | **Runs**, split by layer, experts of a layer kept together |
| Safetensors, any other architecture | **Refused** for serving, evaluation, as a distillation's teacher and as a student the run evaluates, before a machine fetches it; its GGUF build runs whole |
| `--nodes N` without `--allow-split` | **Refused**, naming the flag |
| Fine-tuning, safetensors | **Supported**; training runs transformers' own code, not the product's slice |
| Fine-tuning, GGUF | **Refused at creation**, with how to obtain trainable weights |
| Distillation | **Supported** with a safetensors student, which must be a proven architecture when `--eval-suite` scores it; a quantised teacher is fine, a safetensors teacher must be a proven architecture |
