# Phase 0 Research: OpenRouter Chat Web Application

**Date**: 2026-07-01
**Feature**: `001-openrouter-chat-app`

All package versions below were verified against the public npm registry on 2026-07-01 and
represent the latest stable releases, per Constitution Principle IV (Current & Modern Tooling).

## Decision 1 — Application type & framework

- **Decision**: Client-only single-page application built with **React 19.2** and
  **TypeScript 6.x** (strict mode).
- **Rationale**: The spec is entirely browser-side (local storage only, no backend, no
  accounts — FR-001..FR-005, Assumptions). React is the current, widely adopted choice and
  matches the ChatGPT/Claude-like UX target (FR-031). TypeScript strict is mandated by the
  constitution.
- **Alternatives considered**: Svelte/SolidJS (smaller, but React has the richest ecosystem
  for markdown/streaming and matches the team memory of a Vite+React SPA); server-rendered
  framework like Next.js (rejected — no server or SSR need, adds deployment complexity).

## Decision 2 — Build tooling

- **Decision**: **Vite 8.1** with **@vitejs/plugin-react 6**.
- **Rationale**: Fast dev server + optimized production builds with easy per-route code
  splitting to meet performance budgets (Constitution III). Latest stable major.
- **Alternatives considered**: Create React App (deprecated), raw esbuild/Rollup (more
  manual config).

## Decision 3 — Package manager & runtime

- **Decision**: **pnpm 11.9**, pinned via the `packageManager` field and Corepack. Target
  **Node.js 24 LTS** ("Krypton"), declared via `engines`; a `.nvmrc` pins the version.
- **Rationale**: Constitution IV requires a pinned, reproducible package manager and an active
  LTS Node. pnpm gives fast, disk-efficient, strict installs. Node 24 is the current active
  LTS (Node 26 is current/non-LTS).
- **Alternatives considered**: npm (slower, less strict), yarn (fine, but pnpm preferred for
  strictness and speed); Node 26 current (rejected as baseline — not LTS, though allowed to run).

## Decision 4 — OpenRouter API integration

- **Decision**: Use the **native `fetch` API with `AbortController`**; parse streaming chat
  completions as **Server-Sent Events (SSE)** manually. No SDK dependency.
- **Rationale**:
  - FR-028/FR-029 require immediate, hard cancellation with post-cancel output discarded.
    `AbortController` aborts the fetch and the reader loop deterministically, and the app
    stops applying chunks the moment abort fires — giving precise control the spec demands.
  - FR-020a requires token-by-token streaming; OpenRouter returns OpenAI-style SSE
    (`data: {...}\n\n`, terminated by `data: [DONE]`), trivially read via
    `response.body.getReader()`.
  - Constitution IV favors native platform APIs over redundant dependencies; a chat SDK adds
    weight and abstracts away the exact cancellation control we need.
- **Endpoints**:
  - `GET https://openrouter.ai/api/v1/models` → available models (FR-006, FR-013).
  - `POST https://openrouter.ai/api/v1/chat/completions` with `stream: true` (FR-019, FR-032).
  - Auth via `Authorization: Bearer <API_KEY>`; optional `HTTP-Referer` and `X-Title` headers
    for OpenRouter attribution.
- **Alternatives considered**: `openai` SDK pointed at OpenRouter's base URL (works and is
  well-maintained, but hides stream/abort details and adds a dependency); EventSource API
  (rejected — cannot send POST bodies or custom auth headers).

## Decision 5 — State management

- **Decision**: **Zustand 5** for application state.
- **Rationale**: Small, unopinionated store fits the app's needs: (a) persisted user
  preferences (API key optional, last model, last instruction) synced to local storage, and
  (b) a **session-scoped snapshot** of the dropdown selections captured when a conversation
  session begins, so later local-storage changes from other tabs do not mutate the active
  session (FR-026). Zustand makes it easy to keep the persisted slice and the session slice
  separate.
- **Alternatives considered**: Redux Toolkit (heavier, more boilerplate), React Context +
  reducer (viable but more wiring for the persist/snapshot split).

## Decision 6 — Cross-tab persistence & session isolation

- **Decision**: Persist only `apiKey` (when opted-in), `lastModel`, and `lastInstruction` to
  `localStorage`. On entering the conversation session, **copy** the current model/instruction
  into an in-memory session store that the conversation UI reads from.
- **Rationale**: Satisfies FR-003/FR-017/FR-018 (persist preferences across windows) while
  guaranteeing FR-026 (active session dropdowns unaffected by external local-storage changes).
  The conversation itself is in-memory only (FR-033).
- **Alternatives considered**: Reading live from local storage in the conversation (rejected —
  violates FR-026); `BroadcastChannel` sync (unnecessary; the spec wants isolation, not sync).

## Decision 7 — Styling & design system

- **Decision**: **Tailwind CSS 4.3** with design tokens defined as CSS custom properties
  (Tailwind v4 `@theme`), plus a small set of shared UI primitives (Button, Dropdown, Slider,
  MessageBubble, etc.). `clsx` for conditional class composition.
- **Rationale**: Constitution II mandates a shared component library and design tokens as the
  single source of truth. Tailwind v4 delivers tokenized, consistent styling and a fast,
  ChatGPT/Claude-like layout. The error tint (FR-030) is a dedicated token.
- **Alternatives considered**: CSS Modules (more manual token plumbing), MUI/Chakra (heavier,
  harder to match the target minimalist look).

## Decision 8 — Markdown rendering of assistant responses (XSS-safe)

- **Decision**: Render assistant messages with **react-markdown 10** + `remark-gfm`. Raw HTML
  is **not** enabled (no `rehype-raw`), so embedded HTML in model output is not executed —
  safe by default. `rehype-sanitize` 6 is available as optional defense-in-depth if any HTML
  passthrough is ever introduced. User messages render as plain text.
- **Rationale**: Satisfies FR-020b (markdown with raw HTML disabled/sanitized to prevent XSS)
  while matching ChatGPT/Claude presentation (FR-031) including code blocks and lists.
- **Alternatives considered**: Plain text (poorer UX); `marked` + manual sanitization (more
  glue code and XSS risk); enabling `rehype-raw` (rejected — reintroduces XSS surface).

## Decision 9 — Testing strategy

- **Decision**: **Vitest 4** + **@testing-library/react 16** + **jsdom 29** for unit and
  integration tests; **MSW 2** to mock the OpenRouter HTTP/SSE endpoints; **Playwright 1.61**
  with **@axe-core/playwright 4** for one end-to-end smoke test of the critical happy path plus
  automated WCAG accessibility assertions (FR-034); **web-vitals 5** to measure/assert the Core
  Web Vitals budgets (FR-035).
- **Rationale**: Constitution V requires unit coverage for logic/components and
  integration/e2e for critical flows; Constitution II/III require accessibility and performance
  to be enforced. MSW lets us test model loading, streaming, cancellation, and error handling
  deterministically without hitting OpenRouter; axe-core catches WCAG regressions in CI.
- **Alternatives considered**: Jest (Vitest integrates natively with Vite and is faster);
  Cypress (Playwright is lighter for a single smoke test and has better CI ergonomics).

## Decision 10 — Linting & formatting

- **Decision**: **ESLint 10** (flat config) with **typescript-eslint 8**,
  **eslint-plugin-react-hooks 7**, and **eslint-plugin-jsx-a11y 6**; **Prettier 3.9** for
  formatting. Zero-warning policy enforced in CI.
- **Rationale**: Constitution I (zero-warning lint) and II (accessibility) — jsx-a11y enforces
  WCAG-relevant rules statically.
- **Alternatives considered**: Biome (single fast tool, but ESLint's a11y/hooks plugin
  ecosystem is more mature for this use case).

## Decision 11 — Instructions configuration format

- **Decision**: A typed **TypeScript module** (`src/config/instructions.ts`) exporting a
  `Record<string, string>` of name → instruction text, plus the built-in "No instructions"
  option handled in code.
- **Rationale**: FR-014/FR-015 require an editable static definition. A TS module gives type
  safety and lets developers edit easily; a JSON file was the alternative but loses typing and
  adds a fetch/import step. Starter set: `Clown` and `Researcher` (from the spec).
- **Alternatives considered**: JSON file loaded at runtime (works, but no compile-time
  validation and an extra load path).

## Decision 12 — Searchable model picker (recently-used pinned)

- **Decision**: Build the model picker with **downshift 9** (`useCombobox`) — a headless,
  WAI-ARIA-compliant combobox — styled with Tailwind. It lists the full unfiltered model set
  with type-to-filter, and pins recently-used models (from a `recentModels` local-storage list,
  most-recent first) at the top. The same component is reused on the starter and conversation
  screens.
- **Rationale**: FR-013a/FR-013b require a searchable, accessible dropdown that pins
  recently-used models; a native `<select>` with hundreds of options is poor UX and not
  filterable. downshift provides correct keyboard/ARIA behavior (Constitution II, WCAG 2.2 AA)
  without imposing styling, so it fits the Tailwind design system.
- **Alternatives considered**: native `<select>` (no search, poor with hundreds of entries);
  `react-select` (heavier, opinionated styling); `@ariakit/react` combobox (viable, but
  currently pre-1.0); hand-rolled combobox (high a11y risk).

## Decision 13 — Recently-used model persistence

- **Decision**: Persist a capped list (e.g. the 5 most recent) of model ids in local storage
  under `openrouter.recentModels`, updated whenever a model is selected/used. Stale ids not
  present in the current model list are filtered out at render time.
- **Rationale**: Drives the pinned entries of FR-013a with minimal storage; capping avoids
  unbounded growth. Filtering stale ids covers the "previously selected model no longer
  available" edge case.
- **Alternatives considered**: Unbounded history (storage bloat); deriving recents from a
  single `lastModel` only (insufficient for a pinned list).

## Resolved version matrix (latest stable @ 2026-07-01)

| Concern | Package | Version |
|---------|---------|---------|
| UI | react / react-dom | 19.2.x |
| Language | typescript | 6.0.x |
| Build | vite | 8.1.x |
| React plugin | @vitejs/plugin-react | 6.0.x |
| State | zustand | 5.0.x |
| Styling | tailwindcss | 4.3.x |
| Class utility | clsx | 2.1.x |
| Markdown | react-markdown (+ remark-gfm) | 10.1.x |
| Markdown sanitize (optional) | rehype-sanitize | 6.0.x |
| Model combobox | downshift | 9.4.x |
| Test runner | vitest | 4.1.x |
| Component testing | @testing-library/react | 16.3.x |
| DOM env | jsdom | 29.1.x |
| API mocking | msw | 2.14.x |
| E2E | @playwright/test | 1.61.x |
| A11y testing | @axe-core/playwright | 4.12.x |
| Perf metrics | web-vitals | 5.3.x |
| Lint | eslint | 10.6.x |
| TS lint | @typescript-eslint/* | 8.62.x |
| Hooks lint | eslint-plugin-react-hooks | 7.1.x |
| A11y lint | eslint-plugin-jsx-a11y | 6.10.x |
| Format | prettier | 3.9.x |
| Package manager | pnpm | 11.9.x |
| Runtime | Node.js | 24 LTS (Krypton) |

**Note**: Exact patch versions are pinned by the lockfile at implementation time. Dependencies
are reviewed on a regular cadence per Constitution IV.

## Outstanding NEEDS CLARIFICATION

None. All spec ambiguities were resolved during `/speckit.clarify` (13 clarifications across
sessions); remaining trivial items (pinned-recents count, malformed-chunk skip, cross-screen
focus move) have documented defaults and are settled in the decisions above and the spec's
Assumptions/Edge Cases.
