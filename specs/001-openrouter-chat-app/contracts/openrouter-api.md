# Contract: OpenRouter API (consumed)

The app consumes two OpenRouter endpoints. Base URL: `https://openrouter.ai/api/v1`.
Auth header on every request: `Authorization: Bearer <API_KEY>`.
Optional attribution headers (`HTTP-Referer`, `X-Title`) are **not** sent in this version
(FR — Assumptions).

## 1. List Models — `GET /models`

Used by the Splash/loader screen (FR-006, FR-013).

**Request**

```http
GET /api/v1/models HTTP/1.1
Host: openrouter.ai
Authorization: Bearer <API_KEY>
```

**Response 200** (shape, trimmed to fields the app uses)

```json
{
  "data": [
    { "id": "openai/gpt-4o", "name": "OpenAI: GPT-4o" },
    { "id": "anthropic/claude-3.5-sonnet", "name": "Anthropic: Claude 3.5 Sonnet" }
  ]
}
```

- The app lists **all** returned models, unfiltered (FR-013), mapping each to
  `{ id, name ?? id }`. Duplicate or malformed entries need not be shown and may be excluded
  without error (FR-013c).

**Failure handling**

- Any non-2xx, network failure, or rejected/invalid key → treated as a load failure: show the
  error message with **retry** and **re-enter API key** buttons (FR-008, Edge Case: invalid
  key).
- Empty `data` array → inform the user and offer retry / re-enter key (Edge Case: empty model
  list).

## 2. Chat Completions (streaming) — `POST /chat/completions`

Used to send messages and stream responses (FR-019, FR-020a, FR-032).

**Request**

```http
POST /api/v1/chat/completions HTTP/1.1
Host: openrouter.ai
Authorization: Bearer <API_KEY>
Content-Type: application/json
```

```json
{
  "model": "openai/gpt-4o",
  "stream": true,
  "messages": [
    { "role": "system", "content": "You are a clown." },
    { "role": "user", "content": "Tell me a joke" },
    { "role": "assistant", "content": "..." },
    { "role": "user", "content": "Another one" }
  ]
}
```

- The `system` message is the selected instruction; it is **always included when an instruction
  is selected**, independent of the message-count limit (FR-025a).
- Conversation history is limited to the most recent `messageCount` messages (FR-025), default
  100 (FR-024), excluding cancelled content (FR-029).

**Response 200** — `text/event-stream` (Server-Sent Events)

```text
data: {"choices":[{"delta":{"content":"Hello"}}]}

data: {"choices":[{"delta":{"content":" world"}}]}

data: [DONE]
```

- Each `data:` line (except `[DONE]`) is a JSON chunk; concatenate
  `choices[0].delta.content` into the assistant message as it arrives (FR-020a).
- Stream ends at `data: [DONE]` → message `status = complete`.
- If a `data:` line cannot be parsed as JSON, the raw line is **not** displayed; an error
  notice indicating the line could not be parsed is shown instead (FR-030c).

**Cancellation** (FR-028, FR-029)

- The request is issued with an `AbortController`. Clicking **stop** calls
  `controller.abort()`, which terminates the fetch/stream. Any chunk read after abort is
  dropped and never applied to the message or reused in later requests (SC-004).

**Error handling** (FR-030, FR-030a, FR-030b)

- Non-2xx before streaming, or an error/exception mid-stream → the assistant message goes to
  `status = error`.
- Already-streamed partial content is preserved and the error notice is appended below it in
  the error color (FR-030a).
- Input is re-enabled with the just-sent user text restored for edit/resend/discard; no
  automatic retry (FR-030b).

## Contract Test Expectations (via MSW)

| Scenario | Expected app behavior |
|----------|-----------------------|
| `GET /models` 200 with list | Advance to Starter; dropdown lists all models |
| `GET /models` 401/500/network error | Show load error with retry + re-enter-key |
| `GET /models` empty `data` | Show load error (empty list) with retry + re-enter-key |
| Chat stream emits chunks then `[DONE]` | Assistant bubble streams text, ends `complete` |
| Chat stream aborted mid-way | No further text applied; input re-enabled immediately |
| Chat 500 before any chunk | Assistant message `error`; input restored with sent text |
| Chat error after partial chunks | Partial kept, error appended below in error color |
