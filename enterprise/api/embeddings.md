# Embeddings

`POST /v1/embeddings` on a model served as an embedding model. The catalogue has
one, verified: `qwen3-embedding:0.6b` (Qwen's own Q8_0 GGUF, Apache 2.0, 1024
dimensions).

```bash
sudo diffuse-coordinator model run qwen3-embedding:0.6b
```

It is served beside the chat models, on llama.cpp. `input` is a string or a list
of strings, `encoding_format` is `float` or `base64`. `dimensions` is refused: no
model here declares shorter vectors. A chat model refuses `/v1/embeddings`
(`model_not_embedding`) and an embedding model refuses chat (`model_not_chat`).
