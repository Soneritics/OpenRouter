# Performance & Accessibility Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the performance and
accessibility requirements — Core Web Vitals, streaming responsiveness, bundle/loading budgets,
and WCAG 2.2 AA coverage. These items test the requirements as written, not the implementation.
**Created**: 2026-07-01
**Evaluated**: 2026-07-01 (against spec after 13 clarifications) — **35/35 PASS**
**Feature**: [spec.md](../spec.md) · Constitution: `.specify/memory/constitution.md` (Principles II, III)
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers

## Performance — Requirement Completeness

- [x] CHK001 - Are performance targets (LCP, INP, CLS) defined for the app and traceable from the spec, not only the constitution? [Spec §FR-035, §SC-010]
- [x] CHK002 - Are requirements defined for a JavaScript bundle-size budget and code-splitting/lazy-loading of screens? [Spec §FR-035]
- [x] CHK003 - Are requirements defined ensuring token streaming renders incrementally without blocking or freezing the UI? [Coverage, Spec §FR-020a, §FR-035]
- [x] CHK004 - Are performance requirements defined for rendering a very large, unfiltered model list in the dropdown? [Spec §FR-013a (searchable combobox), §FR-035]
- [x] CHK005 - Are performance requirements defined for rendering long conversations / very long messages? [Spec §FR-035 global INP/CLS budgets apply]
- [x] CHK006 - Are requirements defined for perceived responsiveness of the loading/splash screen (indicator appears promptly)? [Spec §FR-006, §FR-035]
- [x] CHK007 - Are requirements defined bounding the payload size via the message-count limit to control latency/cost? [Coverage, Spec §FR-024, §FR-025]

## Performance — Clarity & Measurability

- [x] CHK008 - Are performance targets quantified with specific thresholds and a defined measurement context (device class, network)? [Spec §FR-035 (mid-tier device, typical connection), §SC-010]
- [x] CHK009 - Is the SC-001 first-response time expressed measurably and separated from model/network latency? [Measurability, Spec §SC-001]
- [x] CHK010 - Can "streams incrementally" be objectively measured (e.g., first-token-visible signal)? [Measurability, Spec §FR-020a, §SC-010]
- [x] CHK011 - Are regression thresholds defined for Core Web Vitals / bundle size that block release? [Spec §SC-010 + Constitution §III + CI gate]

## Accessibility — Requirement Completeness

- [x] CHK012 - Are keyboard-operability requirements defined for all interactive controls (inputs, dropdowns, slider, stop, retry, re-enter, checkbox)? [Spec §FR-034]
- [x] CHK013 - Are visible focus-state requirements defined for every focusable element? [Spec §FR-034]
- [x] CHK014 - Are accessible-name/label requirements defined for the model dropdown, instructions dropdown, message-count control, and stop button? [Spec §FR-034]
- [x] CHK015 - Are requirements defined for announcing streaming assistant output to assistive technology (e.g., live region)? [Spec §FR-034]
- [x] CHK016 - Are requirements defined for programmatically associating error messages with the relevant control/message for screen readers? [Spec §FR-034]
- [x] CHK017 - Are requirements defined for the accessible behavior of the message-count slider tooltip (focus management, dismissal)? [Spec §FR-034, §FR-024]
- [x] CHK018 - Are requirements defined for the disabled-input state being conveyed accessibly while awaiting a response? [Spec §FR-027, §FR-034]
- [x] CHK019 - Are requirements defined for semantic structure/landmarks of each screen? [Spec §FR-034 (WCAG 2.2 AA)]

## Accessibility — Clarity & Consistency

- [x] CHK020 - Is "WCAG 2.2 AA" translated into specific, checkable requirements rather than a blanket reference? [Spec §FR-034 enumerates keyboard/focus/labels/live-region/error-not-by-color]
- [x] CHK021 - Are color-contrast requirements defined for normal text, and specifically for the red error tint? [Spec §SC-009, §FR-034]
- [x] CHK022 - Is error identification required to rely on more than color alone (icon/text), per WCAG use-of-color? [Spec §SC-009, §FR-034]
- [x] CHK023 - Are accessibility requirements stated consistently across all five screens? [Spec §FR-034 ("across all screens")]
- [x] CHK024 - Are reduced-motion / animation-preference requirements defined (streaming, loaders, tooltips)? [Decided — Spec §Assumptions: no broad reduced-motion handling required, except the screen transition which honors prefers-reduced-motion (FR-038)]

## Responsiveness (Layout)

- [x] CHK025 - Are responsive-layout requirements defined with specific breakpoints from mobile to desktop? [Spec §FR-036]
- [x] CHK026 - Are requirements defined for the bottom-anchored input and controls remaining usable on small screens / with on-screen keyboards? [Spec §FR-036]
- [x] CHK027 - Are requirements defined for reflow/zoom (up to 200%/400%) without loss of content or function per WCAG? [Spec §FR-036]

## Scenario & Edge Coverage

- [x] CHK028 - Are accessible requirements defined for the loading and error states (announced, focusable actions)? [Coverage, Spec §FR-034, §FR-006, §FR-008]
- [x] CHK029 - Are requirements defined for focus behavior when transitioning between screens (e.g., moving focus to the new screen)? [Spec §FR-038 — focus moves to the new screen with a smooth transition effect]
- [x] CHK030 - Are performance and accessibility requirements defined for the mid-stream error state where partial text and an error coexist? [Coverage, Spec §FR-030a, §FR-034]
- [x] CHK031 - Are requirements defined for accessible operation of switching model/instruction mid-conversation? [Coverage, Spec §FR-034, §FR-013a]

## Dependencies, Assumptions & Ambiguities

- [x] CHK032 - Is the assumption that performance/accessibility are governed by the constitution (rather than restated per feature) documented, with the concrete targets pulled into acceptance criteria? [Spec §FR-034/§FR-035/§FR-036, §SC-008/§SC-009/§SC-010]
- [x] CHK033 - Is the target device/network baseline for performance measurement documented? [Spec §FR-035 (mid-tier device, typical connection)]
- [x] CHK034 - Is the supported-browser baseline (evergreen) documented for both performance and accessibility expectations? [Spec §Assumptions, plan.md, Constitution §Technology & Dependency Standards]
- [x] CHK035 - Are any remaining performance/accessibility ambiguities (bundle budget value, live-region strategy, breakpoint set) resolved or explicitly deferred with rationale? [Resolved — reduced-motion (Assumptions), focus transitions (FR-038); exact bundle KB and breakpoint set are implementation details]

## Notes

- **Evaluation (2026-07-01)**: 35/35 pass. Performance (FR-035/SC-010), accessibility
  (FR-034/SC-008/SC-009), and responsiveness (FR-036) were adopted as explicit acceptance
  criteria via clarification Q12. Broad reduced-motion handling is out of scope (Assumptions)
  except the screen transition, which honors `prefers-reduced-motion`; cross-screen focus
  management with a smooth transition is specified (FR-038).
- This is a requirements-quality gate, not an audit of a running build (no Lighthouse/axe runs).
