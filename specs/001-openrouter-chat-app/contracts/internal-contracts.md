# Contract: Internal App Interfaces

UI/data contracts internal to the SPA. Types are illustrative; final code lives under `src/`.

## Instruction configuration — `src/config/instructions.ts`

A static, developer-editable map of instruction name → instruction text (FR-014, FR-015).

```ts
export const INSTRUCTIONS: Record<string, string> = {
  Clown: 'You are a clown.',
  Researcher: 'You are a researcher.\nYou only provide answers that you are completely sure of.',
};

// "No instructions" is synthesized in code and is the default (FR-016).
export const NO_INSTRUCTIONS = 'No instructions';
```

**Contract**

- Keys are the dropdown labels; the "No instructions" option is always present and default.
- Selecting "No instructions" means **no** `system` message is sent (FR-016, FR-025a).
- Editing this file is the supported way to change the instruction set.

## Local storage keys

| Key | Value | Written when | Requirement |
|-----|-------|--------------|-------------|
| `openrouter.apiKey` | API key string | User saves key with checkbox on (FR-002/FR-003) | FR-003 |
| `openrouter.lastModel` | model id | User selects a model (FR-017) | FR-017 |
| `openrouter.lastInstruction` | instruction key | User selects an instruction (FR-018) | FR-018 |
| `openrouter.recentModels` | JSON array of model ids (capped, most-recent first) | User selects/uses a model | FR-013a, FR-013b |

- Cleared: `openrouter.apiKey` is removed on "re-enter API key" (FR-010).
- The conversation is **never** written to local storage (FR-033).
- The API key is never logged or included in error output (FR-001a).
- If local storage is unavailable, all keys degrade to session-only in-memory values.

## Application state (Zustand store contract)

```ts
type Screen = 'api-key' | 'loading' | 'load-error' | 'starter' | 'conversation';

interface PreferencesSlice {           // persisted → local storage
  apiKey?: string;
  persistKey: boolean;
  lastModel?: string;
  lastInstruction?: string;
  recentModels: string[];              // capped, most-recent first (FR-013b)
  setApiKey(key: string, persist: boolean): void;
  clearApiKey(): void;                 // FR-010
  setLastModel(id: string): void;      // FR-017 (also updates recentModels)
  setLastInstruction(key: string): void; // FR-018
  pushRecentModel(id: string): void;   // FR-013b (dedupe + cap)
}

interface SessionSlice {               // in-memory snapshot, isolated per session (FR-026)
  model: string;
  instruction: string;
  messageCount: number;                // 5..1000, default 100 (FR-024)
  setModel(id: string): void;          // FR-022 (mid-chat)
  setInstruction(key: string): void;   // FR-023a (mid-chat)
  setMessageCount(n: number): void;    // clamped 5..1000 (SC-007)
}

interface ConversationSlice {          // in-memory only (FR-033)
  screen: Screen;
  models: Model[];
  messages: Message[];
  isAwaiting: boolean;                 // disables input (FR-027)
  send(text: string): Promise<void>;   // FR-019, FR-032
  stop(): void;                        // FR-028/FR-029
}
```

**Behavioral contracts**

- `send` is a no-op for empty/whitespace-only input (Edge Cases).
- While `isAwaiting`, the text input is disabled (FR-027) and a **stop** button is shown
  (FR-028).
- `stop` aborts the in-flight request; post-abort output is discarded (FR-029).
- Session dropdowns read from `SessionSlice`, not from local storage, so external
  local-storage changes do not affect the active session (FR-026).

## Screen contracts (acceptance-aligned)

| Screen | Must render | Requirements |
|--------|-------------|--------------|
| `api-key` | Masked key input (+ reveal toggle) + "save key" checkbox; blocks until non-empty | FR-001, FR-001a, FR-002..FR-004 |
| `loading` | Loading indicator while fetching models | FR-006 |
| `load-error` | Error message + retry + re-enter-key buttons | FR-008..FR-010 |
| `starter` | Greeting, placeholder input, searchable model combobox (recents pinned), instructions dropdown | FR-011..FR-019, FR-013a/b |
| `conversation` | Message list (user plain vs assistant markdown vs error), bottom input, model combobox + instructions dropdown, message-count control, stop button, error styling | FR-020..FR-030b, FR-013a |

## UX / quality contracts (from constitution + spec)

- All interactive controls keyboard-operable with visible focus; the model combobox,
  instructions dropdown, message-count slider, and buttons expose accessible names (WCAG 2.2 AA
  — FR-034, Constitution II; enforced partly by `eslint-plugin-jsx-a11y` and axe-core e2e checks).
- Streaming assistant output is announced to assistive tech (live region); error state conveyed
  by more than color alone (icon/text + red tint) — FR-034, FR-030.
- Assistant content rendered as sanitized markdown (raw HTML disabled); user content plain text
  — FR-020b.
- Error content uses the dedicated error-color design token (a red tint) with WCAG-AA contrast
  — FR-030, SC-009.
- Layout responsive from mobile to desktop with reflow/zoom support; ChatGPT/Claude-like chat
  layout — FR-031, FR-036.
- Core Web Vitals budgets: LCP < 2.5s, INP < 200ms, CLS < 0.1 — FR-035, SC-010.
- The model combobox is a `downshift`-based searchable list over all models with recently-used
  ids pinned on top — FR-013a, FR-013b.
