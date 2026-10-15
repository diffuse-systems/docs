# `diffuse-coordinator deployment show`

One deployment: its engine, max batch, context, placement and slices.

## Synopsis

```
diffuse-coordinator deployment show <DEPLOYMENT_ID> [OPTIONS]
```

## Arguments

| argument | type | required | description |
|---|---|---|---|
| `DEPLOYMENT_ID` | text | yes | The deployment id, as shown by `deployment list` |

## Options

| flag | type | default | description |
|---|---|---|---|
| `--output <OUTPUT>` | one of `table`, `json` | `table` | Output format |

And the [connection options](index.md#connection-options).

## Notes

`max batch` is how many sequences the engine decodes together: what memory holds at the context unless `model serve --max-batch` capped it.

## Examples

```bash
$ diffuse-coordinator deployment show qwen2.5-3b-k2m4p
```

```
deployment  qwen2.5-3b-k2m4p
model       qwen2.5-3b
state       ready
engine      reference x6
max batch   6
context     4096
estimated   14.2 GiB
placement   rechner-01 holds the whole model in RAM
slice       0 on rechner-01 layers 0..36
```

---

[← `diffuse-coordinator deployment`](deployment.md) · [All commands](index.md)
