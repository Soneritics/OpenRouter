<!--
SYNC IMPACT REPORT
Version change: (unversioned template) → 1.0.0
Bump rationale: Initial ratification. First concrete constitution replacing the
  placeholder template, defining five core principles plus supporting sections.
Modified principles: N/A (initial adoption)
  - [PRINCIPLE_1] → I. Code Quality & Maintainability
  - [PRINCIPLE_2] → II. User Experience Consistency
  - [PRINCIPLE_3] → III. Performance by Default
  - [PRINCIPLE_4] → IV. Current & Modern Tooling (Latest Versions)
  - [PRINCIPLE_5] → V. Automated Quality Gates (NON-NEGOTIABLE)
Added sections:
  - Technology & Dependency Standards
  - Development Workflow & Quality Gates
Removed sections: None
Templates requiring updates:
  - ✅ .specify/templates/plan-template.md (generic Constitution Check gate; no change needed)
  - ✅ .specify/templates/spec-template.md (no principle-specific constraints; no change needed)
  - ✅ .specify/templates/tasks-template.md (no principle-specific task types; no change needed)
  - ✅ .specify/templates/checklist-template.md (no constitution references; no change needed)
Follow-up TODOs: None
-->

# OpenRouter Constitution

## Core Principles

### I. Code Quality & Maintainability

Code MUST be correct, readable, and maintainable before it is considered complete.

- All source code MUST be written in TypeScript with `strict` mode enabled; `any` and
  unchecked type assertions are prohibited except where a documented, reviewed exception
  applies.
- Linting and formatting MUST pass with zero warnings and zero errors before merge
  (ESLint zero-warning policy, Prettier for formatting). CI MUST enforce this gate.
- Functions and modules MUST be small, single-purpose, and named for intent. Duplication
  MUST be refactored, not copied (DRY); complexity MUST be justified, not incidental.
- Every change MUST arrive as a focused, reviewable unit with a clear description. At least
  one reviewer approval is REQUIRED before merge to the default branch.
- Public functions, exported APIs, and non-obvious logic MUST be documented; comments
  explain *why*, not *what*.

**Rationale**: Consistent, strictly typed, linted code lowers defect rates and review cost,
and keeps the codebase changeable as it grows.

### II. User Experience Consistency

The product MUST feel like one coherent application across every screen and interaction.

- All UI MUST be composed from a single shared component library / design system. One-off
  components that duplicate existing patterns are prohibited.
- Design tokens (color, spacing, typography, radius, motion) MUST be the single source of
  truth for styling; hard-coded visual values are prohibited.
- Interfaces MUST meet WCAG 2.2 AA accessibility: semantic HTML, keyboard operability,
  visible focus states, and sufficient contrast are REQUIRED.
- Layouts MUST be responsive and function from mobile to desktop breakpoints.
- Loading, empty, error, and success states MUST be handled explicitly and consistently for
  every asynchronous interaction.

**Rationale**: A consistent, accessible UX builds user trust, reduces cognitive load, and
prevents fragmented, hard-to-maintain interface code.

### III. Performance by Default

Performance is a feature and MUST be treated as a first-class requirement, not an
afterthought.

- Every feature MUST define performance budgets and stay within them. Baseline targets:
  Largest Contentful Paint < 2.5s, Interaction to Next Paint < 200ms, and Cumulative
  Layout Shift < 0.1 on a mid-tier device over a typical connection.
- The initial JavaScript bundle MUST stay within an agreed budget; route- and
  component-level code splitting and lazy loading MUST be used for non-critical paths.
- Expensive work MUST be measured before optimizing. Regressions in Core Web Vitals or
  bundle size MUST block release until resolved or explicitly waived by governance.
- Network usage MUST be minimized: cache deliberately, avoid redundant requests, and stream
  or paginate large data sets.

**Rationale**: Fast interfaces directly improve retention and conversion; enforcing budgets
prevents slow, incremental degradation that is costly to reverse later.

### IV. Current & Modern Tooling (Latest Versions)

The project MUST stay on current, well-supported versions of its tools and techniques.

- Dependencies MUST target the latest stable major versions of their libraries. Alpha,
  beta, or deprecated packages are prohibited in production unless a documented exception
  is approved by governance.
- The package manager version MUST be pinned and reproducible. The `packageManager` field in
  `package.json` MUST declare the exact package manager and version (e.g.
  `pnpm@<latest>`), and Corepack MUST be used so every contributor and CI run uses the same
  version.
- Node.js MUST target an active LTS (or newer current) release; the required version MUST be
  declared via `engines` and, where practical, a version file (e.g. `.nvmrc`).
- Modern language and framework techniques MUST be preferred over legacy patterns (e.g.
  current React with hooks and function components over class components; ES modules over
  CommonJS; native platform APIs over redundant polyfills).
- Dependencies MUST be reviewed on a regular cadence (at minimum monthly) and kept
  up to date; security advisories MUST be triaged promptly and high/critical issues resolved
  before the next release.

**Rationale**: Staying current reduces security exposure, unlocks performance and DX
improvements, and avoids the compounding cost and risk of large, deferred upgrades.

### V. Automated Quality Gates (NON-NEGOTIABLE)

Quality MUST be enforced by automation, not by convention alone.

- Automated tests MUST cover new and changed behavior. Business logic and shared components
  MUST have unit tests; critical user flows MUST have integration or end-to-end coverage.
- CI MUST run type-checking, linting, tests, and a production build on every pull request;
  a red pipeline MUST block merge.
- Bug fixes MUST include a regression test that fails before the fix and passes after.
- No change may merge to the default branch with failing, skipped, or disabled gates unless
  an explicit, documented governance waiver is recorded.

**Rationale**: Automated gates make the other principles enforceable and repeatable,
catching regressions before they reach users.

## Technology & Dependency Standards

- **Stack**: The application is a TypeScript single-page application built with a modern,
  Vite-based toolchain and current React. New tooling choices MUST prefer actively
  maintained, widely adopted options.
- **Package manager**: A single package manager MUST be used across the project, pinned via
  `packageManager` and Corepack. Mixing package managers or committing multiple lockfiles is
  prohibited. The lockfile MUST be committed and CI MUST install with a frozen/immutable
  lockfile.
- **Configuration & secrets**: Secrets MUST NOT be committed to the repository. Environment
  configuration MUST be provided via environment variables or an approved secrets manager.
- **Supported baselines**: Node.js LTS and current evergreen browsers are the supported
  baseline; dropping or adding a baseline is a governance decision.

## Development Workflow & Quality Gates

- **Branching & review**: Work happens on short-lived branches merged via pull request. At
  least one approving review and a green CI pipeline are REQUIRED before merge.
- **Required checks**: type-check, lint (zero warnings), unit/integration tests, production
  build, and dependency/security audit MUST all pass before merge.
- **Performance & accessibility checks**: Changes affecting the UI MUST verify accessibility
  and stay within performance budgets before release.
- **Definition of Done**: A change is done only when it is implemented, tested, documented as
  needed, passing all gates, and compliant with this constitution.

## Governance

This constitution supersedes other practices and conventions where they conflict. All pull
requests and reviews MUST verify compliance with these principles, and any deviation MUST be
justified in writing and recorded.

- **Amendments**: Changes to this constitution require a pull request describing the change
  and its rationale, review and approval by project maintainers, and a version bump per the
  policy below. Dependent templates and guidance MUST be updated in the same change.
- **Versioning policy**: This document follows semantic versioning.
  - **MAJOR**: Backward-incompatible governance changes, principle removals, or redefinitions.
  - **MINOR**: A new principle or section, or materially expanded guidance.
  - **PATCH**: Clarifications, wording, and non-semantic refinements.
- **Compliance review**: Compliance is enforced continuously through the automated quality
  gates above and at code review. Waivers MUST be explicit, documented, time-bound, and
  approved by maintainers.

**Version**: 1.0.0 | **Ratified**: 2026-07-01 | **Last Amended**: 2026-07-01
