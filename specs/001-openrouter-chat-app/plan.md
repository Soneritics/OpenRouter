# Implementation Plan: OpenRouter Chat Web Application

**Branch**: `001-openrouter-chat-app` | **Date**: 2026-07-01 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-openrouter-chat-app/spec.md`

## Summary

A browser-only, single-page chat application for openrouter.ai. The user provides an OpenRouter
API key (optionally saved to local storage), the app loads the available models, and the user
holds a streaming conversation with a chosen model — switching model or instruction mid-chat,
tuning how much history is sent, cancelling in-flight responses, and seeing errors distinctly.

**Technical approach**: React 19 + TypeScript (strict) SPA built with Vite 8; state in Zustand
(persisted preferences slice + isolated in-memory session slice + in-memory conversation);
OpenRouter accessed via native `fetch` + `AbortController` with manual SSE parsing for
token-by-token streaming and deterministic cancellation; Tailwind CSS 4 design tokens + a small
shared component library for the ChatGPT/Claude-like UI; markdown rendering of assistant
messages via react-markdown (raw HTML disabled). Quality enforced by ESLint (zero-warning) +
Prettier + strict TS, and tested with Vitest + Testing Library + MSW, with a Playwright
happy-path smoke test. All tooling is on the latest stable major versions and pnpm is pinned
via `packageManager` + Corepack, per the project constitution.

## Technical Context

**Language/Version**: TypeScript 6.x (strict), targeting ES2023 modules

**Primary Dependencies**: React 19.2, React DOM 19.2, Vite 8.1, @vitejs/plugin-react 6,
Zustand 5, Tailwind CSS 4.3, clsx 2.1, react-markdown 10 (+ remark-gfm; raw HTML disabled for
XSS safety per FR-020b), downshift 9 (headless, WAI-ARIA searchable combobox for the model
picker, FR-013a)

**Storage**: Browser `localStorage` for preferences only (API key opt-in, last model, last
instruction, recently-used model ids). No backend, no database. Conversation is in-memory only
(FR-033).

**Testing**: Vitest 4 + @testing-library/react 16 + jsdom 29 + MSW 2 (unit/integration);
@playwright/test 1.61 with @axe-core/playwright 4 (e2e smoke + automated accessibility checks,
FR-034); web-vitals 5 to assert Core Web Vitals budgets (FR-035)

**Target Platform**: Modern evergreen browsers (desktop + mobile); static hosting

**Project Type**: Single-page web application (frontend only), single project at repo root

**Performance Goals**: LCP < 2.5s, INP < 200ms, CLS < 0.1 on a mid-tier device (Constitution
III); token streaming rendered incrementally without blocking the UI; per-screen code splitting

**Constraints**: Deterministic hard-cancel of streaming requests (post-cancel output dropped);
instruction always sent regardless of history limit; session dropdowns isolated from external
local-storage changes; WCAG 2.2 AA accessibility

**Scale/Scope**: 5 screens (api-key, loading/load-error, starter, conversation); single active
in-memory conversation; model list may contain hundreds of entries (shown unfiltered)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Evaluated against `.specify/memory/constitution.md` v1.0.0.

| Principle | Assessment | Status |
|-----------|------------|--------|
| I. Code Quality & Maintainability | TypeScript strict; ESLint zero-warning + Prettier in CI; small single-purpose modules (screens, store slices, api client, ui primitives); public functions documented | ✅ PASS |
| II. User Experience Consistency | Single shared component library + Tailwind v4 design tokens (incl. error token); WCAG 2.2 AA via semantic HTML + jsx-a11y lint + focus states; responsive; explicit loading/empty/error/success states | ✅ PASS |
| III. Performance by Default | Vite build; per-screen code splitting + lazy loading; streaming rendered incrementally; Core Web Vitals budgets defined; bundle budget tracked in CI | ✅ PASS |
| IV. Current & Modern Tooling | Latest stable majors (React 19, Vite 8, TS 6, Vitest 4, ESLint 10, Tailwind 4, etc.); pnpm 11.9 pinned via `packageManager` + Corepack; Node 24 LTS via `engines`; hooks/function components, ES modules, native fetch | ✅ PASS |
| V. Automated Quality Gates | Vitest unit + integration; MSW-driven contract tests; Playwright smoke for critical flow; CI runs typecheck + lint + test + build; regression tests for bug fixes | ✅ PASS |

**Initial gate**: PASS — no violations.

**Post-design re-check (after Phase 1)**: PASS — the data model, API/internal contracts, and
quickstart introduce no unjustified complexity. The dependencies added during the design
refresh (downshift for an accessible searchable model picker, @axe-core/playwright and
web-vitals for accessibility/performance gates) directly serve Constitution II & III and are on
latest stable versions per Constitution IV. Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-openrouter-chat-app/
├── plan.md              # This file (/speckit.plan output)
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── openrouter-api.md
│   └── internal-contracts.md
├── checklists/
│   └── requirements.md
└── tasks.md             # Phase 2 output (/speckit.tasks — NOT created here)
```

### Source Code (repository root)

Single-project SPA at the repository root (matches team convention: Vite + React + TS SPA).

```text
index.html
package.json                 # packageManager: pnpm@11.9.x; engines.node >=24
pnpm-lock.yaml
vite.config.ts
tsconfig.json
.nvmrc                       # 24
eslint.config.js             # flat config (ESLint 10)
.prettierrc
tailwind.config.ts           # or CSS-first @theme tokens
playwright.config.ts

.github/
└── workflows/
    └── ci.yml            # typecheck + lint + test + build + e2e + audit on every PR (T008)

src/
├── main.tsx                 # app bootstrap
├── App.tsx                  # screen router (state-machine driven)
├── config/
│   └── instructions.ts      # static instruction sets + "No instructions"
├── types/
│   └── domain.ts            # Model, Message, Conversation, prefs, session types
├── state/
│   ├── store.ts             # Zustand store (preferences + session + conversation slices)
│   └── persist.ts           # localStorage read/write helpers
├── api/
│   └── openrouter.ts        # fetchModels(); streamChat() with AbortController + SSE parsing
├── lib/
│   └── context.ts           # build request messages (instruction + last-N history)
├── screens/
│   ├── ApiKeyScreen.tsx
│   ├── LoadingScreen.tsx
│   ├── LoadErrorScreen.tsx
│   ├── StarterScreen.tsx
│   └── ConversationScreen.tsx
└── components/              # shared UI primitives / design system
    ├── Button.tsx
    ├── Dropdown.tsx              # simple select (instructions)
    ├── ModelCombobox.tsx        # downshift searchable model picker, recently-used pinned (FR-013a)
    ├── ApiKeyInput.tsx          # masked input + show/hide reveal toggle (FR-001a)
    ├── MessageCountControl.tsx   # number button → slider tooltip (5..1000)
    ├── MessageBubble.tsx         # user vs assistant vs error styling
    ├── MarkdownMessage.tsx       # react-markdown wrapper (raw HTML disabled, FR-020b)
    └── ...

tests/
├── unit/                    # store logic, context assembly, clamping, SSE parser, recent-models
├── integration/             # screen flows with MSW-mocked OpenRouter
├── mocks/                   # MSW handlers for /models and /chat/completions (SSE)
└── e2e/                     # Playwright happy-path smoke + axe a11y check
```

**Structure Decision**: Single frontend project at the repository root. There is no backend or
shared package, so the multi-project (backend/frontend) layout is unnecessary. Code is organized
by responsibility — `screens/` for the state-machine views, `components/` for the shared design
system, `state/` for the Zustand store and persistence, `api/` for the OpenRouter client, and
`lib/` for pure request-assembly logic (independently unit-testable per Constitution I/V).

## Complexity Tracking

No constitution violations — no entries required.
