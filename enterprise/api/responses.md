# The Responses API

`POST /v1/responses`, on every model that chats.

| Request | Served |
|---|---|
| `input` as a string, or items: `message` (`input_text`), `function_call`, `function_call_output`, `reasoning` | yes |
| `instructions` | yes, as the first system message |
| `tools` of type `function`, `tool_choice`, `parallel_tool_calls` | yes |
| `max_output_tokens`, `temperature`, `top_p`, `text.format`, `reasoning.effort`, `stream`, `user` | yes |
| `web_search`, `file_search`, `computer_use`, `code_interpreter`, `image_generation`, `mcp`, `shell` | refused: these are tools OpenAI runs, and nothing here runs them |
| `previous_response_id`, `conversation`, `store: true`, `background` | refused |

The output has `reasoning` items (with a `reasoning_text` part), a `message` with
`output_text`, and `function_call` items. A stream starts with
`response.created` and `response.in_progress`, adds each item and its part before
its first delta, numbers every event with `sequence_number`, and ends with
`response.completed` (or `response.incomplete` when `max_output_tokens` was
reached).

## Why there is no `previous_response_id`

Answering it means keeping each response on the deployment, and this product
keeps no content: its audit trail holds counts and durations, never a prompt or
an answer. Every response says `"store": false`. Send the whole conversation in
`input`, as the clients on the [compatibility](/enterprise/compatibility) page
do. Keeping responses for a limited time is an open decision.
