# UX & Interaction Consistency Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the UX and interaction
requirements (completeness, clarity, consistency, measurability, coverage) before
implementation. These items test the requirements as written — not the implementation.
**Created**: 2026-07-01
**Evaluated**: 2026-07-01 (against spec after 13 clarifications) — **43/43 PASS**
**Feature**: [spec.md](../spec.md)
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers

## Requirement Completeness

- [x] CHK001 - Are UX requirements defined for every screen in the flow (api-key, loading, load-error, starter, conversation)? [Completeness, Spec §FR-001–FR-030b]
- [x] CHK002 - Is the visual distinction between user and assistant messages specified beyond "visually distinct" (e.g., alignment, color, container)? [Completeness, Spec §FR-020, §FR-020b, §Assumptions]
- [x] CHK003 - Are requirements defined for how the streaming (in-progress) assistant message is visually indicated while tokens arrive? [Gap, Spec §FR-020a, §FR-027]
- [x] CHK004 - Are loading-indicator requirements for the splash/loader screen specified (appearance, placement, duration behavior)? [Completeness, Spec §FR-006]
- [x] CHK005 - Are requirements defined for the disabled-input visual state while a response is awaited? [Gap, Spec §FR-027]
- [x] CHK006 - Are the appearance and placement requirements for the "stop" button specified? [Completeness, Spec §FR-028]
- [x] CHK007 - Are requirements defined for the message-count control's collapsed (number button) and expanded (slider tooltip) presentations? [Completeness, Spec §FR-024]
- [x] CHK008 - Are requirements defined for how model and instruction dropdowns are labeled/titled on both the starter and conversation screens? [Completeness, Spec §FR-013a, §FR-014, §FR-022, §FR-023]
- [x] CHK009 - Are empty-state UX requirements defined for the conversation before any message exists? [Gap — starter screen is the pre-conversation state, §FR-011–FR-019]
- [x] CHK010 - Are requirements defined for how a restored (post-error) message text appears in the re-enabled input? [Completeness, Spec §FR-030b]

## Requirement Clarity

- [x] CHK011 - Is "look and feel similar to ChatGPT and Claude" quantified with concrete, verifiable UX attributes rather than a subjective comparison? [Ambiguity, Spec §FR-031, §Assumptions]
- [x] CHK012 - Is the "distinct error color (a red tint)" specified precisely enough (token/contrast) to be objectively applied? [Clarity, Spec §FR-030, §SC-009, §FR-034]
- [x] CHK013 - Is the exact greeting text and its placement/typography specified? [Clarity, Spec §FR-011]
- [x] CHK014 - Is the input placeholder text specified verbatim and its behavior on focus/typing clarified? [Clarity, Spec §FR-012]
- [x] CHK015 - Is the submit interaction unambiguous (Enter submits; is Shift+Enter/newline behavior defined)? [Ambiguity, Spec §Assumptions]
- [x] CHK016 - Is "immediately" for cancellation defined in observable UX terms (input re-enabled, stop button removed)? [Clarity, Spec §FR-029]
- [x] CHK017 - Is the tooltip trigger/dismiss behavior for the message-count slider specified (click to open, how it closes)? [Clarity, Spec §FR-024]

## Requirement Consistency

- [x] CHK018 - Are the model and instruction dropdown requirements consistent between the starter screen and the conversation screen? [Consistency, Spec §FR-013a/§FR-022, §FR-014/§FR-023]
- [x] CHK019 - Is the treatment of mid-chat editability consistent and clearly stated for both model (FR-022) and instruction (FR-023a) dropdowns? [Consistency, Spec §FR-022, §FR-023a]
- [x] CHK020 - Do the error-display requirements read consistently across load errors (FR-008) and in-conversation errors (FR-030)? [Consistency, Spec §FR-008, §FR-030]
- [x] CHK021 - Is the error-color styling requirement applied consistently to all error surfaces (partial-stream error, standalone error)? [Consistency, Spec §FR-030, §FR-030a]
- [x] CHK022 - Are "No instructions" default-selection requirements consistent between initial state and the persisted-preference path? [Consistency, Spec §FR-016, §FR-018]

## Acceptance Criteria Quality (Measurability)

- [x] CHK023 - Can the "visually distinct" user/assistant requirement be objectively verified against defined criteria? [Measurability, Spec §FR-020, §SC-005]
- [x] CHK024 - Is the SC-005 error-recognition target (95%) traceable to concrete, testable styling requirements? [Measurability, Spec §SC-005, §FR-030, §SC-009]
- [x] CHK025 - Are the message-count bounds (5–1000, default 100) stated as objectively verifiable acceptance criteria? [Measurability, Spec §FR-024, §SC-007]
- [x] CHK026 - Is the first-response-time outcome (SC-001) tied to defined UX states (key entry → first streamed token)? [Measurability, Spec §SC-001]

## Scenario Coverage (UX Flows)

- [x] CHK027 - Are UX requirements defined for the primary flow (key → load → starter → first message → streamed reply)? [Coverage, Spec §User Story 1]
- [x] CHK028 - Are UX requirements defined for the returning-user flow where screens/selections are pre-populated? [Coverage, Spec §User Story 2]
- [x] CHK029 - Are UX requirements defined for the error-recovery flow (load error → retry / re-enter key)? [Coverage, Spec §FR-008–FR-010]
- [x] CHK030 - Are UX requirements defined for the cancel-mid-stream flow (stop → discard → input re-enabled)? [Coverage, Spec §FR-028, §FR-029]
- [x] CHK031 - Are UX requirements defined for mid-conversation model/instruction switching and its visible effect on subsequent turns? [Coverage, Spec §FR-022, §FR-023a]

## Edge Case Coverage

- [x] CHK032 - Are UX requirements defined for empty/whitespace-only submissions (no visible action)? [Edge Case, Spec §Edge Cases, §Assumptions]
- [x] CHK033 - Are UX requirements defined for an empty model list and a stale/unavailable saved model in the dropdown? [Edge Case, Spec §Edge Cases]
- [x] CHK034 - Are UX requirements defined for very long model lists (hundreds of unfiltered entries) in the dropdown (scanability, selection)? [Resolved by searchable combobox, Spec §FR-013a]
- [x] CHK035 - Are UX requirements defined for long messages and rich content (code blocks, lists) rendering within message bubbles? [Spec §FR-020b]
- [x] CHK036 - Are UX requirements defined for the mid-stream error case where partial text and an appended error coexist in one bubble? [Edge Case, Spec §FR-030a]

## Non-Functional UX (Accessibility & Responsiveness)

- [x] CHK037 - Are keyboard-operability and visible-focus requirements defined for all interactive controls (inputs, dropdowns, slider, stop button)? [Spec §FR-034]
- [x] CHK038 - Are accessible-labeling requirements defined for the dropdowns, the message-count slider, and the stop button? [Spec §FR-034]
- [x] CHK039 - Are responsive-layout requirements defined for the chat UI from mobile to desktop breakpoints? [Spec §FR-036]
- [x] CHK040 - Are contrast requirements for the error tint (and general text) specified to meet WCAG 2.2 AA? [Spec §FR-030, §SC-009, §FR-034]

## Dependencies, Assumptions & Ambiguities

- [x] CHK041 - Is the assumption that the ChatGPT/Claude "familiar layout" (bubbles, bottom-anchored input) is not a pixel-exact copy explicitly recorded and bounded? [Assumption, Spec §Assumptions]
- [x] CHK042 - Is the dependency of dropdown session-isolation behavior (FR-026) on a clearly defined "session" boundary documented in UX terms? [Assumption, Spec §FR-026]
- [x] CHK043 - Are any remaining UX ambiguities (e.g., newline entry, markdown scope) either resolved in the spec or explicitly deferred with rationale? [Resolved: §Assumptions (Shift+Enter), §FR-020b (markdown)]

## Notes

- **Evaluation (2026-07-01)**: All 43 items pass. UX ambiguities flagged in the first pass
  (accessibility, responsiveness, long model list, markdown, newline entry, ChatGPT/Claude
  bounding) were resolved by clarifications Q9–Q13 (FR-013a, FR-020b, FR-034, FR-036) and the
  Assumptions/Edge Cases updates.
- This is a requirements-quality gate, not an implementation test suite.
