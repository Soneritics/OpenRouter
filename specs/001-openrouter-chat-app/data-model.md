# Phase 1 Data Model: OpenRouter Chat Web Application

**Date**: 2026-07-01
**Feature**: `001-openrouter-chat-app`

This app has no backend database. "Data model" here describes the in-memory and
local-storage domain types. Types are illustrative (final code lives in `src/types/`).

## Entities

### ApiKeyState

Represents the user's OpenRouter credential and how it is retained.

| Field | Type | Notes |
|-------|------|-------|
| `value` | `string` | The API key. Non-empty to proceed (FR-001). |
| `persisted` | `boolean` | Whether the key is saved to local storage (FR-002..FR-004). |

- **Lifecycle**: entered on API-Key screen → held in memory for the session; if `persisted`,
  also written to local storage. Cleared entirely on "re-enter API key" (FR-010).

### Model

An AI model available through OpenRouter (FR-013).

| Field | Type | Notes |
|-------|------|-------|
| `id` | `string` | OpenRouter model id, used in API requests. Unique. |
| `name` | `string` | Display label (falls back to `id`). |

- **Source**: `GET /api/v1/models` response, listed **unfiltered** (FR-013).
- **Validation**: a stored `lastModel` that is absent from the current list falls back to a
  valid default (Edge Case: previously selected model no longer available).

### InstructionSet

A named guiding instruction from static config, plus the built-in "No instructions" option.

| Field | Type | Notes |
|-------|------|-------|
| `key` | `string` | Display name, e.g. `Clown`, `Researcher`, or `No instructions`. Unique. |
| `text` | `string \| null` | Instruction text; `null` for "No instructions". |

- **Source**: `src/config/instructions.ts` (`Record<string, string>`), with
  `No instructions` synthesized in code as the default (FR-014..FR-016).

### UserPreferences (persisted in local storage)

| Field | Type | Local Storage Key | Notes |
|-------|------|-------------------|-------|
| `apiKey` | `string?` | `openrouter.apiKey` | Only present when the user opted to save (FR-003). Never logged or shown in errors (FR-001a). |
| `lastModel` | `string?` | `openrouter.lastModel` | Model id (FR-017). |
| `lastInstruction` | `string?` | `openrouter.lastInstruction` | Instruction key (FR-018). |
| `recentModels` | `string[]` | `openrouter.recentModels` | Capped list (e.g. 5) of recently-used model ids, most-recent first; pins entries in the searchable model picker (FR-013a, FR-013b). |

- Preferences are the only cross-window shared state. Conversation content is never persisted
  (FR-033).
- If local storage is unavailable (private mode / quota), the app falls back to session-only
  behavior and does not persist preferences (Edge Cases).
- Stale `recentModels` ids absent from the current model list are filtered out at render time
  (Edge Cases).

### SessionSelections (in-memory, session-scoped snapshot)

Captured when the conversation session begins; isolates the active session from later
local-storage changes made by other tabs (FR-026).

| Field | Type | Notes |
|-------|------|-------|
| `model` | `string` | Currently selected model id; editable mid-chat (FR-022). |
| `instruction` | `string` | Currently selected instruction key; editable mid-chat (FR-023a). |
| `messageCount` | `number` | Context window size, 5..1000, default 100 (FR-024). |

- **Validation**: `messageCount` MUST be clamped to `[5, 1000]` (FR-024, SC-007).
- **Note**: `model` and `instruction` may change during the session but are seeded from
  `UserPreferences`; changes here do not have to write back to preferences unless desired.

### Message

A single conversation entry (in-memory only).

| Field | Type | Notes |
|-------|------|-------|
| `id` | `string` | Client-generated unique id. |
| `role` | `'user' \| 'assistant'` | Distinguishes sent vs received (FR-020). |
| `content` | `string` | Text; assistant content grows during streaming (FR-020a). |
| `status` | `'pending' \| 'streaming' \| 'complete' \| 'error' \| 'cancelled'` | Lifecycle. |
| `error` | `string?` | Error notice text when `status === 'error'` (FR-030, FR-030a). |

- **State transitions (assistant message)**:
  - `pending` → `streaming` (first chunk) → `complete` (on `[DONE]`).
  - `streaming` → `error` on API failure; partial `content` is retained and `error` is set
    (FR-030a).
  - `streaming`/`pending` → `cancelled` on user stop; content received after abort is dropped
    and never stored (FR-029).

### Conversation (in-memory only)

| Field | Type | Notes |
|-------|------|-------|
| `messages` | `Message[]` | Ordered oldest→newest. Discarded on reload (FR-033). |

- **Context assembly for a request** (FR-025, FR-025a, FR-032):
  1. If an instruction is selected (not "No instructions"), prepend it as a separate `system`
     directive — **always included**, independent of the message limit.
  2. Append the last `messageCount` messages of history (user + assistant), excluding
     `cancelled` content.

## Application State Machine (screen flow)

```text
        no stored key            key entered / loaded
API-KEY ───────────────► (proceed) ─────────────► LOADING
   ▲                                                 │
   │ re-enter key (clears stored key)                │ models loaded
   │                                                 ▼
   └───────────────── LOAD-ERROR ◄──── fail ──── (fetch models)
                          │  retry ─────────────────► LOADING
                          ▼
                       STARTER ──(Enter message)──► CONVERSATION
```

- **Screens**: `api-key`, `loading`, `load-error`, `starter`, `conversation`.
- `api-key` is skipped when a persisted key exists (FR-005).
- `load-error` offers **retry** (re-fetch, FR-009) and **re-enter API key** (clear + back to
  `api-key`, FR-010).

## Validation Rules Summary

| Rule | Source |
|------|--------|
| API key must be non-empty before proceeding | FR-001 |
| Empty/whitespace-only messages are ignored | Edge Cases |
| `messageCount` clamped to 5..1000 (default 100) | FR-024, SC-007 |
| Instruction always sent when selected, regardless of message limit | FR-025a |
| Post-cancel output discarded; never shown or reused | FR-029, SC-004 |
| Partial text kept on mid-stream error, error appended | FR-030a |
| Stale stored model falls back to a valid default | Edge Cases |
