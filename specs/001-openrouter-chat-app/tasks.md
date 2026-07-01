# Tasks: OpenRouter Chat Web Application

**Input**: Design documents from `/specs/001-openrouter-chat-app/`

**Prerequisites**: plan.md, spec.md (required); research.md, data-model.md, contracts/, quickstart.md

**Tests**: INCLUDED — the project constitution (Principle V, NON-NEGOTIABLE) mandates automated
tests; quickstart.md defines the validation scenarios these tests implement.

**Organization**: Tasks are grouped by user story (US1–US4) for independent implementation and
testing. US1 is the MVP; US2–US4 are additive increments on the same app shell. This revision
incorporates the `/speckit.analyze` findings (CI gate, dependency audit, and reload / no-timeout
test coverage).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: US1–US4 (setup/foundational/polish tasks have no story label)
- Paths are repository-root-relative per plan.md (single-project SPA)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, tooling, and quality gates

- [ ] T001 Scaffold the Vite + React 19 + TypeScript (strict) SPA: `index.html`, `src/main.tsx`, `vite.config.ts`, `tsconfig.json` (strict), and `package.json` with `packageManager: "pnpm@11.9.x"`, `engines.node: ">=24"`, and scripts (`dev`, `build`, `preview`, `typecheck`, `lint`, `test`, `test:e2e`, `audit`); add `.nvmrc` (24)
- [ ] T002 [P] Add runtime dependencies (react, react-dom, zustand, tailwindcss, clsx, react-markdown, remark-gfm, downshift, web-vitals) and install with a frozen lockfile via Corepack/pnpm
- [ ] T003 [P] Add dev dependencies (typescript, @vitejs/plugin-react, vitest, @testing-library/react, @testing-library/user-event, jsdom, msw, @playwright/test, @axe-core/playwright, eslint, @typescript-eslint/*, eslint-plugin-react-hooks, eslint-plugin-jsx-a11y, prettier)
- [ ] T004 [P] Configure ESLint flat config `eslint.config.js` (typescript-eslint, react-hooks, jsx-a11y; zero-warning) and Prettier `.prettierrc`
- [ ] T005 [P] Configure Tailwind CSS 4 with design tokens in `src/styles/theme.css` (color/spacing/typography/radius + a dedicated `--color-error` red-tint token meeting WCAG-AA contrast)
- [ ] T006 [P] Configure Vitest (`vitest.config.ts`) with jsdom + `tests/setup.ts`, and MSW server bootstrap `tests/mocks/server.ts`
- [ ] T007 [P] Configure Playwright (`playwright.config.ts`) with @axe-core/playwright wiring for e2e + accessibility checks
- [ ] T008 Create the CI workflow `.github/workflows/ci.yml` (Corepack/pnpm, frozen install) running `typecheck` + `lint` (zero-warning) + `test` + `build` + `test:e2e` + `pnpm audit` on every pull request, blocking merge on failure (Constitution §V, §Development Workflow — closes analyze D1/D2)

**Checkpoint**: Toolchain builds, lints, and runs an empty test suite; CI pipeline is defined.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core types, state, API client, and shared primitives that ALL user stories need

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T009 [P] Define domain types in `src/types/domain.ts` (Model, Message, Conversation, ApiKeyState, UserPreferences incl. `recentModels`, SessionSelections, Screen) per data-model.md
- [ ] T010 [P] Implement local-storage helpers in `src/state/persist.ts` (keys `openrouter.apiKey|lastModel|lastInstruction|recentModels`; get/set/remove; graceful fallback when storage is unavailable)
- [ ] T011 [P] Create instruction config in `src/config/instructions.ts` (`INSTRUCTIONS` with `Clown`/`Researcher`, `NO_INSTRUCTIONS` default)
- [ ] T012 [P] Implement `fetchModels()` in `src/api/openrouter.ts` (GET /models, Bearer auth only — no attribution headers; map to `{id, name}`; exclude duplicate/malformed entries per FR-013c; treat non-2xx/empty as load failure) per contracts/openrouter-api.md
- [ ] T013 Implement `streamChat()` in `src/api/openrouter.ts` (POST /chat/completions `stream:true`, `AbortController`, SSE reader parsing `data:` chunks and `[DONE]`, stop applying chunks on abort, no app-level timeout per FR-032a; on an unparseable data line, surface a parse-error notice instead of the raw line per FR-030c) (depends on T009)
- [ ] T014 [P] Implement request-context assembly in `src/lib/context.ts` (always include selected instruction as `system`; append last-N non-cancelled history) per FR-025/FR-025a (depends on T009)
- [ ] T015 Implement Zustand store in `src/state/store.ts` with preferences + session + conversation slices and the `Screen` state machine; conversation state is in-memory only (FR-033) (depends on T009, T010)
- [ ] T016 [P] Create MSW handlers in `tests/mocks/handlers.ts` for GET /models (success/empty/error) and POST /chat/completions (SSE stream, mid-stream error, pre-stream 500) (depends on T009)
- [ ] T017 [P] Build shared `Button` primitive in `src/components/Button.tsx` (keyboard/focus accessible)
- [ ] T018 Build app shell + screen router in `src/App.tsx` (renders the active screen from store state; on screen change, move keyboard focus to the new screen with a smooth transition effect that honors `prefers-reduced-motion` per FR-038) (depends on T015)
- [ ] T019 [P] Add web-vitals reporting hook in `src/lib/vitals.ts` (LCP/INP/CLS) for perf assertions
- [ ] T020 [P] Unit test the SSE parser and abort behavior of `streamChat()` in `tests/unit/openrouter.test.ts` (depends on T013, T016)
- [ ] T021 [P] Unit test context assembly (instruction always present, N-limit, cancelled excluded) in `tests/unit/context.test.ts` (depends on T014)
- [ ] T022 [P] Unit test persistence + storage-unavailable fallback in `tests/unit/persist.test.ts` (depends on T010)

**Checkpoint**: Foundation ready — user stories can now be built.

---

## Phase 3: User Story 1 - Start and hold a conversation (Priority: P1) 🎯 MVP

**Goal**: Enter a key → load models → starter screen → send a message → stream a reply and
continue the conversation.

**Independent Test**: With a (mock) valid key, models load, typing a message on the starter
screen opens the conversation and the assistant reply streams token-by-token; follow-up
messages continue the thread; reloading starts a fresh conversation.

### Tests for User Story 1

- [ ] T023 [P] [US1] Integration test of the first-run flow (api-key → loading → starter → conversation streaming) in `tests/integration/conversation-flow.test.tsx`
- [ ] T024 [P] [US1] Component test: `ModelCombobox` type-to-filter + selection + pinned recents in `tests/integration/model-combobox.test.tsx`
- [ ] T025 [P] [US1] Integration test: remounting/reloading the app discards the conversation and starts fresh (FR-033) in `tests/integration/session-reset.test.tsx` (closes analyze E1)

### Implementation for User Story 1

- [ ] T026 [P] [US1] Build `ApiKeyInput` (masked input + show/hide reveal toggle, FR-001a) in `src/components/ApiKeyInput.tsx`
- [ ] T027 [P] [US1] Build `ModelCombobox` (downshift searchable list over all models, recently-used pinned, accessible) in `src/components/ModelCombobox.tsx`
- [ ] T028 [P] [US1] Build `Dropdown` primitive for instructions in `src/components/Dropdown.tsx`
- [ ] T029 [P] [US1] Build `MarkdownMessage` (react-markdown + remark-gfm, raw HTML disabled) in `src/components/MarkdownMessage.tsx`
- [ ] T030 [P] [US1] Build `MessageBubble` (distinct user plain-text vs assistant markdown styling) in `src/components/MessageBubble.tsx`
- [ ] T031 [US1] Build `ApiKeyScreen` (masked input, save-key checkbox, block empty submit) in `src/screens/ApiKeyScreen.tsx` (depends on T026, T015)
- [ ] T032 [P] [US1] Build `LoadingScreen` (loading indicator) in `src/screens/LoadingScreen.tsx`
- [ ] T033 [US1] Wire app flow: on key submit → `loading` + `fetchModels()`; on success → `starter` in `src/App.tsx`/store (depends on T012, T015, T018)
- [ ] T034 [US1] Build `StarterScreen` (greeting "I'm the genie in a virtual bottle", placeholder input, `ModelCombobox`, instructions `Dropdown`, Enter-to-send, ignore empty) in `src/screens/StarterScreen.tsx` (depends on T027, T028, T015)
- [ ] T035 [US1] Implement the send + streaming flow in the store (`send()` builds context via `src/lib/context.ts`, calls `streamChat()`, appends tokens to the assistant message) (depends on T013, T014, T015)
- [ ] T036 [US1] Build `ConversationScreen` (message list rendering `MessageBubble`/`MarkdownMessage`, bottom input, `ModelCombobox` + instructions `Dropdown`) in `src/screens/ConversationScreen.tsx` (depends on T029, T030, T027, T028, T035)

**Checkpoint**: US1 is a fully functional streaming chat MVP, testable end-to-end.

---

## Phase 4: User Story 2 - Persist key & preferences across windows (Priority: P2)

**Goal**: Saved key skips the key screen; last model/instruction preselected; recently-used
models pinned — all persisted in local storage.

**Independent Test**: Save a key + choose model/instruction, reload/new window → key screen
skipped, selections preselected, recents pinned; unchecked key is not persisted.

### Tests for User Story 2

- [ ] T037 [P] [US2] Integration test: persisted key skips api-key, preselects model/instruction, pins recents, and non-persist path does not save, in `tests/integration/persistence.test.tsx`

### Implementation for User Story 2

- [ ] T038 [US2] Wire preferences persistence in the store (save/skip API key by checkbox, persist `lastModel`/`lastInstruction`) (depends on T015, T010)
- [ ] T039 [US2] Implement startup hydration: load stored key → skip to `loading`; else `api-key` (FR-005) (depends on T038, T018)
- [ ] T040 [US2] Preselect model/instruction from preferences with stale-value fallback to a valid default (Edge Cases) in `StarterScreen`/store (depends on T038, T034)
- [ ] T041 [US2] Implement `recentModels` update (dedupe + cap at 5, most-recent-first, FR-013b) and source `ModelCombobox` pinned entries from it, filtering stale ids (depends on T027, T038)

**Checkpoint**: US1 + US2 both work; returning users skip setup.

---

## Phase 5: User Story 3 - Recover from connection & API errors (Priority: P2)

**Goal**: Model-load failures offer retry/re-enter-key; in-flight requests are cancellable;
API errors display distinctly with correct partial/restore behavior.

**Independent Test**: Failed model load shows retry + re-enter-key (clears key); cancelling
mid-stream discards output and re-enables input; a mid-stream error keeps partial text and
appends a red error; a pre-stream error restores the sent text into the input.

### Tests for User Story 3

- [ ] T042 [P] [US3] Integration test: model-load error → retry and → re-enter-key (clears stored key) in `tests/integration/load-error.test.tsx`
- [ ] T043 [P] [US3] Integration test: cancel-mid-stream discards output + re-enables input; mid-stream error keeps partial + red notice; pre-stream error restores input text, in `tests/integration/cancel-and-errors.test.tsx`
- [ ] T044 [P] [US3] Unit/integration test: no application-level timeout — an in-flight request stays open until completion, error, or user cancel (FR-032a) in `tests/unit/no-timeout.test.ts` (closes analyze E2)

### Implementation for User Story 3

- [ ] T045 [US3] Build `LoadErrorScreen` (error message, retry, re-enter-key) in `src/screens/LoadErrorScreen.tsx` (depends on T018)
- [ ] T046 [US3] Wire load-error handling: on `fetchModels()` failure/empty → `load-error`; retry re-fetches (FR-009); re-enter-key clears stored key → `api-key` (FR-010) (depends on T033, T045)
- [ ] T047 [US3] Implement `stop()`/cancel in the store (abort the controller; discard any post-abort chunks; re-enable input immediately) per FR-028/FR-029 (depends on T035)
- [ ] T048 [US3] Implement chat error handling in `send()`: pre-stream error → error message + restore sent text (FR-030b); mid-stream error → retain partial + append error (FR-030a) (depends on T035)
- [ ] T049 [US3] Add awaiting state UI to `ConversationScreen`: disable input while awaiting (FR-027) and show a `stop` button (FR-028) (depends on T036, T047)
- [ ] T050 [US3] Add error styling to `MessageBubble` using the error token, conveying error by icon/text + red tint (not color alone, FR-030/SC-009) (depends on T030)

**Checkpoint**: US1–US3 work; the app is resilient to failures and cancellation.

---

## Phase 6: User Story 4 - Tune context & switch models mid-chat (Priority: P3)

**Goal**: Change model/instruction mid-conversation and adjust how many messages are sent
(5–1000, default 100), with session dropdowns isolated from other tabs.

**Independent Test**: Switching the model mid-chat routes the next request to it; changing the
instruction applies only to subsequent turns; the message-count control opens a slider bounded
5–1000 (default 100); external local-storage changes don't alter the active session's dropdowns.

### Tests for User Story 4

- [ ] T051 [P] [US4] Integration test: mid-chat model switch affects next request; instruction change applies to subsequent turns; message-count slider bounds/default; session isolation (FR-026), in `tests/integration/tuning.test.tsx`

### Implementation for User Story 4

- [ ] T052 [P] [US4] Build `MessageCountControl` (number button → slider tooltip, clamp 5–1000, default 100, keyboard/accessible) in `src/components/MessageCountControl.tsx`
- [ ] T053 [US4] Wire mid-chat model change to the session slice so the next request uses the new model (FR-022) (depends on T036, T035)
- [ ] T054 [US4] Wire mid-chat instruction change to apply to subsequent requests only (FR-023a) (depends on T035)
- [ ] T055 [US4] Integrate `MessageCountControl` into `ConversationScreen` and feed the value into context assembly (FR-024/FR-025) (depends on T052, T035)
- [ ] T056 [US4] Ensure the conversation session captures a dropdown snapshot isolated from later local-storage changes by other tabs (FR-026) (depends on T015)

**Checkpoint**: All four user stories are functional and independently testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility, performance, security, and end-to-end validation gates

- [ ] T057 [P] Add Playwright happy-path e2e smoke (key → load → send → stream) with an SC-001 upper-bound timing assertion (key entry → first token, excluding model latency) in `tests/e2e/smoke.spec.ts`
- [ ] T058 [P] Add axe accessibility assertions across screens (keyboard, focus, labels, live region, error-not-by-color) in `tests/e2e/a11y.spec.ts` (FR-034/SC-008/SC-009)
- [ ] T059 [P] Implement route/screen-level code splitting + lazy loading and assert Core Web Vitals budgets (LCP<2.5s, INP<200ms, CLS<0.1) via web-vitals in `tests/e2e/perf.spec.ts` (FR-035/SC-010)
- [ ] T060 [P] Responsive-layout pass (mobile→desktop breakpoints, bottom-anchored input, reflow/zoom) per FR-036
- [ ] T061 [P] Security test: assert the API key never appears in errors/logs, that raw HTML in model output does not execute, and that no analytics/third-party network calls are made, in `tests/unit/security.test.ts` (FR-001a/FR-020b/FR-037)
- [ ] T062 [P] Add `README.md` (setup via Corepack/pnpm, scripts, CI) and document how to edit `src/config/instructions.ts` and the recently-used-models cap
- [ ] T063 Run all quickstart.md validation scenarios A–F and fix any gaps
- [ ] T064 Final quality gate: `pnpm typecheck && pnpm lint && pnpm test && pnpm build && pnpm test:e2e && pnpm audit` all green (zero warnings) — mirrors CI (T008)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies — start immediately
- **Foundational (Phase 2)**: depends on Setup — BLOCKS all user stories
- **US1 (Phase 3)**: depends on Foundational — the MVP; US2–US4 build on its screens
- **US2 (Phase 4)**, **US3 (Phase 5)**, **US4 (Phase 6)**: depend on Foundational + US1 screens; independently testable increments
- **Polish (Phase 7)**: depends on the desired user stories being complete

### User Story Dependencies

- **US1 (P1)**: foundational only — standalone MVP
- **US2 (P2)**: extends US1 (persistence layer over existing screens)
- **US3 (P2)**: extends US1 (error/cancel paths over the conversation + loader)
- **US4 (P3)**: extends US1 (controls over the conversation screen)

### Within Each User Story

- Tests written first and expected to fail before implementation (TDD per Constitution V)
- Components/primitives before the screens that compose them
- Store/send flow before screen wiring
- Story complete before moving to the next priority

### Parallel Opportunities

- Setup: T002–T007 in parallel after T001; T008 (CI) after scripts exist in T001
- Foundational: T009–T012, T014, T016, T017, T019 in parallel; then T013, T015, T018; then unit tests T020–T022 in parallel
- US1: T023–T025 (tests) and T026–T030, T032 (independent components) in parallel
- US2/US3/US4 can be staffed in parallel by different developers once US1 is done
- Polish: T057–T062 largely parallel

---

## Parallel Example: User Story 1

```bash
# Tests (write first, expect fail):
Task: "Integration test first-run flow in tests/integration/conversation-flow.test.tsx"   # T023
Task: "Component test ModelCombobox in tests/integration/model-combobox.test.tsx"          # T024
Task: "Integration test session reset on reload in tests/integration/session-reset.test.tsx" # T025

# Independent components together:
Task: "Build ApiKeyInput in src/components/ApiKeyInput.tsx"        # T026
Task: "Build ModelCombobox in src/components/ModelCombobox.tsx"    # T027
Task: "Build Dropdown in src/components/Dropdown.tsx"              # T028
Task: "Build MarkdownMessage in src/components/MarkdownMessage.tsx"# T029
Task: "Build MessageBubble in src/components/MessageBubble.tsx"    # T030
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) and Phase 2 (Foundational)
2. Complete Phase 3 (US1)
3. **STOP and VALIDATE**: run US1 integration + smoke; demo the streaming chat MVP

### Incremental Delivery

1. Setup + Foundational → foundation ready
2. US1 → validate → demo (MVP)
3. US2 → validate → demo (returning-user persistence)
4. US3 → validate → demo (resilience: retry/cancel/errors)
5. US4 → validate → demo (tuning + mid-chat switching)
6. Polish → a11y/perf/security gates green

---

## Notes

- [P] = different files, no incomplete dependencies
- [Story] labels map tasks to US1–US4 for traceability
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate a story independently
- All work must pass the zero-warning lint, strict typecheck, tests, build, e2e, and audit gates
  (enforced locally by T064 and in CI by T008)
