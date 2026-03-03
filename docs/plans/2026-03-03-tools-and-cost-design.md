# Tools + Cost Display — Design Document

**Date:** 2026-03-03
**Deliverable:** Add web search, URL fetch, and per-response cost display to `claude-local.html`

---

## Overview

Two capabilities are added to the existing single-file Claude chat UI:

1. **Tools** — the model can search the web and fetch arbitrary URLs
2. **Cost display** — each assistant response shows its dollar cost via a lightning bolt icon

---

## Tools

### web_search

Anthropic's built-in server-side tool. Declared in the API request as:

```json
{ "type": "web_search_20250305", "name": "web_search" }
```

Requires adding `anthropic-beta: web-search-2025-03-05` to request headers. Anthropic executes the search; no third-party API key needed.

### fetch_url

Custom client-side tool. Declared with JSON schema `{ url: string }`. When the model calls it, the browser executes `fetch(url)` and returns the response body as text, capped at 20,000 characters. On CORS failure, a descriptive error string is returned so the model can report it to the user.

---

## Tool Loop Architecture

`API.send()` becomes a loop instead of a single round-trip:

1. Send `messages` + `tools` to API
2. If response contains `tool_use` blocks → execute each tool → append `tool_result` message → go to 1
3. If response is pure text → call `onDone`

A cap of 10 iterations prevents runaway loops.

### Streaming changes

The SSE parser must handle additional event types:

- `content_block_start` with `type: "tool_use"` → begin accumulating a tool call (capture `id`, `name`)
- `input_json_delta` → concatenate delta to tool input JSON buffer
- `content_block_stop` → tool call complete; store for execution after stream ends
- `message_stop` → execute all accumulated tool calls, then start next turn

Tool calls do not emit tokens during streaming — only text deltas are streamed to `onToken`.

### Non-streaming changes

Parse `content` array from response. Collect `tool_use` blocks, execute them, append `tool_result`, re-request.

---

## UI — Tool Call Indicator

When the model issues a tool call, a muted indicator row appears in the chat:

```
[search icon]  Searching "Claude API pricing"…
[link icon]    Fetching https://docs.anthropic.com/…
```

- Styled as a distinct `tool-call` row (not a message bubble)
- Muted text color (`--text3`), small font, italic
- Removed from the DOM once the final reply renders (replaced by the assistant message)

---

## Cost Display

The API returns `usage.input_tokens` and `usage.output_tokens` in every response. For streaming, these come from `message_start` (input) and `message_delta` (output).

Cost is calculated as:

```
cost = (input_tokens / 1_000_000 × input_price) + (output_tokens / 1_000_000 × output_price)
```

### Prices (hardcoded per model)

| Model | Input ($/1M) | Output ($/1M) |
|---|---|---|
| claude-opus-4-6 | $15.00 | $75.00 |
| claude-sonnet-4-6 | $3.00 | $15.00 |
| claude-haiku-4-5-20251001 | $0.80 | $4.00 |

### Display

A lightning bolt icon + formatted cost appears in the message header of each assistant response, beside the timestamp:

```
Claude  ⚡ $0.0041  12:34
```

- Font: JetBrains Mono, small, muted gold (`--accent` at reduced opacity)
- Tooltip on hover: `1,240 in · 380 out`
- Not shown for error messages or aborted responses (no usage data)

### Accumulating usage across tool turns

When the tool loop runs multiple turns, usage is accumulated across all turns and displayed as a single total on the final assistant message.

---

## Model Selector Verification

The model selector value is read at send time (`UI.els.modelSelect.value`) and passed to `API.send()`. Switching models mid-conversation takes effect on the next message. The per-conversation `model` field is updated when the selector changes so history accurately reflects which model was used.

---

## Settings

No new settings toggles. Tools are always active. (Future: per-tool toggles could be added to the Settings modal.)

---

## Error Handling

- `fetch_url` CORS failure → return `{ error: "CORS: site blocked cross-origin requests" }` as tool result
- `fetch_url` network failure → return `{ error: "<message>" }` as tool result
- Tool loop cap exceeded → stop loop, call `onError("Tool loop limit reached")`
- Missing `usage` in response → skip cost display silently
