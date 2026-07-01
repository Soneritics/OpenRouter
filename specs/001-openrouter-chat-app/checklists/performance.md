# Performance & Accessibility Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the performance and
accessibility requirements — Core Web Vitals, streaming responsiveness, bundle/loading budgets,
and WCAG 2.2 AA coverage. These items test the requirements as written, not the implementation.
**Created**: 2026-07-01
**Feature**: [spec.md](../spec.md) · Constitution: `.specify/memory/constitution.md` (Principles II, III)
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers

## Performance — Requirement Completeness

- [ ] CHK001 - Are performance targets (LCP, INP, CLS) defined for the app and traceable from the spec, not only the constitution? [Gap, Constitution §III]
- [ ] CHK002 - Are requirements defined for a JavaScript bundle-size budget and code-splitting/lazy-loading of screens? [Gap, Constitution §III]
- [ ] CHK003 - Are requirements defined ensuring token streaming renders incrementally without blocking or freezing the UI? [Coverage, Spec §FR-020a, Constitution §III]
- [ ] CHK004 - Are performance requirements defined for rendering a very large, unfiltered model list in the dropdown? [Gap, Spec §FR-013]
- [ ] CHK005 - Are performance requirements defined for rendering long conversations / very long messages? [Gap, Spec §FR-020]
- [ ] CHK006 - Are requirements defined for perceived responsiveness of the loading/splash screen (indicator appears promptly)? [Gap, Spec §FR-006]
- [ ] CHK007 - Are requirements defined bounding the payload size via the message-count limit to control latency/cost? [Coverage, Spec §FR-024, §FR-025]

## Performance — Clarity & Measurability

- [ ] CHK008 - Are performance targets quantified with specific thresholds and a defined measurement context (device class, network)? [Clarity, Constitution §III]
- [ ] CHK009 - Is the SC-001 first-response time expressed measurably and separated from model/network latency? [Measurability, Spec §SC-001]
- [ ] CHK010 - Can "streams incrementally" be objectively measured (e.g., first-token-visible signal)? [Measurability, Spec §FR-020a]
- [ ] CHK011 - Are regression thresholds defined for Core Web Vitals / bundle size that block release? [Gap, Constitution §III]

## Accessibility — Requirement Completeness

- [ ] CHK012 - Are keyboard-operability requirements defined for all interactive controls (inputs, dropdowns, slider, stop, retry, re-enter, checkbox)? [Gap, Constitution §II]
- [ ] CHK013 - Are visible focus-state requirements defined for every focusable element? [Gap, Constitution §II]
- [ ] CHK014 - Are accessible-name/label requirements defined for the model dropdown, instructions dropdown, message-count control, and stop button? [Gap, Spec §FR-013, §FR-022, §FR-024, §FR-028]
- [ ] CHK015 - Are requirements defined for announcing streaming assistant output to assistive technology (e.g., live region)? [Gap, Spec §FR-020a]
- [ ] CHK016 - Are requirements defined for programmatically associating error messages with the relevant control/message for screen readers? [Gap, Spec §FR-030]
- [ ] CHK017 - Are requirements defined for the accessible behavior of the message-count slider tooltip (focus management, dismissal)? [Gap, Spec §FR-024]
- [ ] CHK018 - Are requirements defined for the disabled-input state being conveyed accessibly while awaiting a response? [Gap, Spec §FR-027]
- [ ] CHK019 - Are requirements defined for semantic structure/landmarks of each screen? [Gap, Constitution §II]

## Accessibility — Clarity & Consistency

- [ ] CHK020 - Is "WCAG 2.2 AA" translated into specific, checkable requirements rather than a blanket reference? [Clarity, Constitution §II]
- [ ] CHK021 - Are color-contrast requirements defined for normal text, and specifically for the red error tint? [Gap, Spec §FR-030, Constitution §II]
- [ ] CHK022 - Is error identification required to rely on more than color alone (icon/text), per WCAG use-of-color? [Gap, Spec §FR-030, §SC-005]
- [ ] CHK023 - Are accessibility requirements stated consistently across all five screens? [Consistency, Constitution §II]
- [ ] CHK024 - Are reduced-motion / animation-preference requirements defined (streaming, loaders, tooltips)? [Gap, Constitution §II]

## Responsiveness (Layout)

- [ ] CHK025 - Are responsive-layout requirements defined with specific breakpoints from mobile to desktop? [Gap, Spec §FR-031, Constitution §II]
- [ ] CHK026 - Are requirements defined for the bottom-anchored input and controls remaining usable on small screens / with on-screen keyboards? [Gap, Spec §FR-021, §FR-031]
- [ ] CHK027 - Are requirements defined for reflow/zoom (up to 200%/400%) without loss of content or function per WCAG? [Gap, Constitution §II]

## Scenario & Edge Coverage

- [ ] CHK028 - Are accessible requirements defined for the loading and error states (announced, focusable actions)? [Coverage, Spec §FR-006, §FR-008]
- [ ] CHK029 - Are requirements defined for focus behavior when transitioning between screens (e.g., moving focus to the new screen)? [Gap]
- [ ] CHK030 - Are performance and accessibility requirements defined for the mid-stream error state where partial text and an error coexist? [Coverage, Spec §FR-030a]
- [ ] CHK031 - Are requirements defined for accessible operation of switching model/instruction mid-conversation? [Coverage, Spec §FR-022, §FR-023a]

## Dependencies, Assumptions & Ambiguities

- [ ] CHK032 - Is the assumption that performance/accessibility are governed by the constitution (rather than restated per feature) documented, with the concrete targets pulled into acceptance criteria? [Assumption, Constitution §II, §III]
- [ ] CHK033 - Is the target device/network baseline for performance measurement documented? [Assumption, Gap, Constitution §III]
- [ ] CHK034 - Is the supported-browser baseline (evergreen) documented for both performance and accessibility expectations? [Assumption, Constitution §Technology & Dependency Standards]
- [ ] CHK035 - Are any remaining performance/accessibility ambiguities (bundle budget value, live-region strategy, breakpoint set) resolved or explicitly deferred with rationale? [Ambiguity, Gap]

## Notes

- Check items off as the requirement is confirmed present, clear, and testable: `[x]`.
- `[Gap]` = a requirement that appears **missing** (often because it is only implied by the
  constitution); add measurable, feature-level requirements or explicitly reference the
  constitution target before this gate passes.
- `[Ambiguity]`/`[Conflict]` = requires a spec edit to disambiguate before release.
- This is a requirements-quality gate, not an audit of a running build (no Lighthouse/axe runs).
