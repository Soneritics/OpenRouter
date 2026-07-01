# API & Streaming Integration Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the requirements governing
OpenRouter integration — model retrieval, streaming chat completions, cancellation, context
assembly, authentication, and error handling. These items test the requirements as written,
not the implementation.
**Created**: 2026-07-01
**Feature**: [spec.md](../spec.md) · Contracts: [openrouter-api.md](../contracts/openrouter-api.md)
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers

## Requirement Completeness

- [ ] CHK001 - Are requirements defined for retrieving the model list, including which fields (id, name) are required and how missing fields are handled? [Completeness, Spec §FR-006, §FR-013]
- [ ] CHK002 - Are requirements defined for how the API key is attached to every request (auth scheme) and what happens when it is absent/invalid? [Completeness, Spec §FR-001, §FR-008]
- [ ] CHK003 - Are requirements defined for the streaming request payload (model, message list, streaming enabled)? [Completeness, Spec §FR-019, §FR-032]
- [ ] CHK004 - Are requirements defined for how streamed chunks are accumulated into the assistant message until completion? [Completeness, Spec §FR-020a]
- [ ] CHK005 - Are requirements defined for detecting stream completion (end-of-stream signal) distinct from an error? [Gap, Spec §FR-020a]
- [ ] CHK006 - Are requirements defined for constructing request context: instruction directive plus the last-N history messages? [Completeness, Spec §FR-025, §FR-025a, §FR-032]
- [ ] CHK007 - Are requirements defined for excluding cancelled content from any subsequent request context? [Completeness, Spec §FR-029]
- [ ] CHK008 - Are requirements defined for the retry action re-issuing the model-load request with the current key? [Completeness, Spec §FR-009]
- [ ] CHK009 - Are requirements defined for whether/which attribution or optional headers are sent, or explicitly out of scope? [Gap]

## Requirement Clarity

- [ ] CHK010 - Is "immediately cancelled" defined precisely in terms of aborting the in-flight request and ceasing chunk application? [Clarity, Spec §FR-028, §FR-029]
- [ ] CHK011 - Is the distinction between a user cancellation (discard partial) and a mid-stream error (keep partial) stated unambiguously? [Clarity, Spec §FR-029, §FR-030a]
- [ ] CHK012 - Is "no more than the configured number of most-recent messages" clear about whether the instruction and the new user message count toward N? [Ambiguity, Spec §FR-025, §FR-025a]
- [ ] CHK013 - Is it clear which failures qualify as a "connection/authorization failure" on the loader screen vs. an in-conversation error? [Clarity, Spec §FR-008, §FR-030]
- [ ] CHK014 - Is "all models returned by OpenRouter, unfiltered" clear about ordering and handling of duplicate/malformed entries? [Clarity, Spec §FR-013]
- [ ] CHK015 - Is the meaning of "output received after cancelling ... ignored and dropped" clear about in-flight buffered chunks already read? [Clarity, Spec §FR-029]

## Requirement Consistency

- [ ] CHK016 - Are auth-failure handling requirements consistent between model loading (FR-008) and chat requests (FR-030)? [Consistency, Spec §FR-008, §FR-030]
- [ ] CHK017 - Is the retained-partial-text rule (FR-030a) consistent with the context-assembly rule about what content may be re-sent (FR-025/FR-029)? [Consistency, Spec §FR-025, §FR-029, §FR-030a]
- [ ] CHK018 - Are streaming requirements (FR-020a) consistent with cancellation requirements about stopping chunk application (FR-029)? [Consistency, Spec §FR-020a, §FR-029]
- [ ] CHK019 - Is the model used for a request consistently defined when the model is switched mid-conversation? [Consistency, Spec §FR-022, §FR-032]
- [ ] CHK020 - Are the contract expectations in openrouter-api.md consistent with the functional requirements they cite? [Consistency, Contracts]

## Acceptance Criteria Quality (Measurability)

- [ ] CHK021 - Is the no-leaked-cancelled-content outcome (SC-004) tied to objectively testable request-construction requirements? [Measurability, Spec §SC-004, §FR-029]
- [ ] CHK022 - Is the mid-chat model-switch outcome (SC-006) expressed as a verifiable requirement on the next request's model? [Measurability, Spec §SC-006, §FR-022]
- [ ] CHK023 - Is the message-count bound (5–1000, default 100) expressed as an objectively verifiable request-size constraint? [Measurability, Spec §FR-024, §SC-007]
- [ ] CHK024 - Are streaming behavior expectations (incremental delivery) verifiable via defined observable signals? [Measurability, Spec §FR-020a]

## Scenario Coverage (Request/Response Flows)

- [ ] CHK025 - Are requirements defined for the successful model-load → advance-to-starter flow? [Coverage, Spec §FR-006, §FR-007]
- [ ] CHK026 - Are requirements defined for the successful send → stream → complete flow? [Coverage, Spec §FR-019, §FR-020a]
- [ ] CHK027 - Are requirements defined for the send → user-cancel flow (abort, discard, re-enable input)? [Coverage, Spec §FR-028, §FR-029]
- [ ] CHK028 - Are requirements defined for the send → error-before-any-chunk flow (no partial, restore input text)? [Coverage, Spec §FR-030, §FR-030b]
- [ ] CHK029 - Are requirements defined for the send → error-after-partial-chunks flow (keep partial, append error)? [Coverage, Spec §FR-030a]
- [ ] CHK030 - Are requirements defined for the load-failure → retry and load-failure → re-enter-key flows? [Coverage, Spec §FR-008–FR-010]

## Edge Case & Failure Coverage

- [ ] CHK031 - Are requirements defined for an empty model list returned by the API? [Edge Case, Spec §Edge Cases]
- [ ] CHK032 - Are requirements defined for a previously selected model no longer present in the returned list? [Edge Case, Spec §Edge Cases]
- [ ] CHK033 - Are requirements defined for a malformed/partial stream chunk (unparseable data line)? [Gap]
- [ ] CHK034 - Are requirements defined for a network drop mid-stream (as opposed to an API error response)? [Gap, Spec §FR-030a]
- [ ] CHK035 - Are requirements defined for the cancellation-race edge case (response completes as cancel is triggered)? [Edge Case, Spec §Edge Cases]
- [ ] CHK036 - Are requirements defined for message-count larger than available history (send all)? [Edge Case, Spec §Edge Cases]
- [ ] CHK037 - Are requirements defined for rate-limiting / throttling responses from OpenRouter (e.g., 429)? [Gap]

## Non-Functional (Reliability & Performance of Integration)

- [ ] CHK038 - Are request timeout requirements defined for model loading and chat requests? [Gap, Constitution III]
- [ ] CHK039 - Are requirements defined to ensure streaming rendering does not block the UI (incremental, responsive)? [Coverage, Spec §FR-020a, Constitution III]
- [ ] CHK040 - Are requirements defined for how error messages are surfaced without exposing raw/sensitive API details? [Gap, Spec §Assumptions]

## Dependencies, Assumptions & Ambiguities

- [ ] CHK041 - Is the dependency on OpenRouter's streaming (SSE) response format documented and its version/shape assumptions stated? [Assumption, Contracts]
- [ ] CHK042 - Is the assumption that responses may arrive in parts (enabling cancel/partial behavior) explicitly recorded? [Assumption, Spec §Assumptions]
- [ ] CHK043 - Is the assumption that specific OpenRouter error wording need not be reproduced verbatim documented and bounded? [Assumption, Spec §Assumptions]
- [ ] CHK044 - Are any remaining integration ambiguities (retry semantics, timeout values, rate-limit handling) either resolved or explicitly deferred with rationale? [Ambiguity, Gap]

## Notes

- Check items off as the requirement is confirmed present, clear, and testable: `[x]`.
- `[Gap]` = a requirement that appears **missing**; add to the spec or explicitly exclude
  before this gate passes.
- `[Ambiguity]`/`[Conflict]` = requires a spec edit to disambiguate before release.
- This is a requirements-quality gate, not an implementation/contract test suite (though it
  cross-references contracts/openrouter-api.md).
