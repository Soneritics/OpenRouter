# Security & Privacy Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the security and privacy
requirements — API-key storage and lifecycle, sensitive-data handling, untrusted content
rendering, transport, and error exposure. These items test the requirements as written, not
the implementation.
**Created**: 2026-07-01
**Evaluated**: 2026-07-01 (against spec after 13 clarifications) — **35/35 PASS**
**Feature**: [spec.md](../spec.md) · Constitution: `.specify/memory/constitution.md`
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers / security reviewer

## Requirement Completeness

- [x] CHK001 - Are requirements defined for where and how the API key is stored when the user opts to save it? [Completeness, Spec §FR-002, §FR-003]
- [x] CHK002 - Are requirements defined for the not-persisted case (session-only key, never written to durable storage)? [Completeness, Spec §FR-004]
- [x] CHK003 - Are requirements defined for fully clearing the stored key on "re-enter API key"? [Completeness, Spec §FR-010]
- [x] CHK004 - Are requirements defined for whether the API key is ever included in logs, telemetry, or error output? [Spec §FR-001a — never]
- [x] CHK005 - Are requirements defined for how the key is transmitted (transport security / HTTPS) to OpenRouter? [Spec §Assumptions — HTTPS]
- [x] CHK006 - Are requirements defined prohibiting secrets from being committed to the repository or bundled build artifacts? [Constitution §Technology & Dependency Standards]
- [x] CHK007 - Are requirements defined for rendering untrusted model output safely (no execution of embedded HTML/scripts)? [Spec §FR-020b]
- [x] CHK008 - Are requirements defined for handling untrusted content in error messages surfaced to the UI? [Spec §FR-030 (plain-text notice), §FR-001a]
- [x] CHK009 - Are requirements defined for the key's visibility in the input field (masking/reveal) on the API-Key screen? [Spec §FR-001a]

## Requirement Clarity

- [x] CHK010 - Is "saved in local storage" clear about the exact scope (origin-bound, per-browser) and its cross-window implications? [Clarity, Spec §FR-003, data-model.md]
- [x] CHK011 - Is "clears any locally stored API key" unambiguous about clearing all key copies (persisted and in-memory)? [Clarity, Spec §FR-010, §FR-001a]
- [x] CHK012 - Is the boundary between "session-only" and "persisted" key handling precisely defined? [Clarity, Spec §FR-003, §FR-004]
- [x] CHK013 - Is "user-friendly error messaging" clear that it excludes raw credentials/sensitive request details? [Ambiguity, Spec §FR-001a, §Assumptions]

## Requirement Consistency

- [x] CHK014 - Are key-clearing requirements on re-enter (FR-010) consistent with the persisted/non-persisted storage rules (FR-003/FR-004)? [Consistency, Spec §FR-003, §FR-004, §FR-010]
- [x] CHK015 - Is the "no server-side account system, local storage only" assumption consistently reflected across all data-handling requirements? [Consistency, Spec §Assumptions]
- [x] CHK016 - Are safe-rendering requirements consistent across assistant messages and error surfaces? [Consistency, Spec §FR-020b, §FR-030]

## Acceptance Criteria Quality (Measurability)

- [x] CHK017 - Can "key is not persisted when unchecked" be objectively verified against a defined storage requirement? [Measurability, Spec §FR-004]
- [x] CHK018 - Can "key fully cleared on re-enter" be objectively verified (no residual copies)? [Measurability, Spec §FR-010]
- [x] CHK019 - Are safe-rendering requirements stated as objectively verifiable criteria (e.g., raw HTML disabled)? [Measurability, Spec §FR-020b]

## Threat & Scenario Coverage

- [x] CHK020 - Are requirements defined to mitigate XSS via malicious model output rendered in the conversation? [Coverage, Spec §FR-020b]
- [x] CHK021 - Are requirements defined for protecting the key against exposure to other origins/tabs beyond the intended cross-window reuse? [Coverage, Spec §FR-003, §FR-026, §Assumptions]
- [x] CHK022 - Are requirements defined for behavior on a shared/public device (explicit non-persist path and clearing)? [Coverage, Spec §FR-002, §FR-004, §FR-010]
- [x] CHK023 - Are requirements defined for what data (if any) leaves the browser besides requests to OpenRouter? [Spec §Assumptions — key only to OpenRouter; conversation in-memory (FR-033)]

## Edge Case Coverage

- [x] CHK024 - Are requirements defined for a corrupted or tampered stored key value? [Handled as invalid key → auth failure, Spec §Edge Cases, §FR-008/§FR-010]
- [x] CHK025 - Are requirements defined for a rejected/expired key (treated as auth failure, path to re-enter)? [Edge Case, Spec §Edge Cases, §FR-008, §FR-010]
- [x] CHK026 - Are requirements defined for local storage being unavailable/disabled (private mode, quota)? [Spec §Edge Cases — session-only fallback]
- [x] CHK027 - Are requirements defined to ensure cancelled/errored partial content does not persist sensitive data unexpectedly? [Edge Case, Spec §FR-029, §FR-033]

## Data Protection & Privacy

- [x] CHK028 - Are requirements defined limiting conversation data to in-memory only (no durable persistence)? [Completeness, Spec §FR-033]
- [x] CHK029 - Are requirements defined for what conversation content is transmitted to OpenRouter and bounded by the message-count limit? [Coverage, Spec §FR-025, §FR-032]
- [x] CHK030 - Are requirements defined regarding third-party/analytics data collection, or is its absence stated? [Spec §FR-037 — no analytics/third-party collection]
- [x] CHK031 - Is the privacy expectation that the key never leaves the browser except to authenticate with OpenRouter explicitly stated? [Spec §Assumptions, §FR-037]

## Dependencies, Assumptions & Ambiguities

- [x] CHK032 - Is the assumption that local storage is an acceptable store for the API key documented with its risk trade-off? [Assumption, Spec §FR-003, §Assumptions]
- [x] CHK033 - Is the dependency on OpenRouter over a secure transport (HTTPS) documented? [Spec §Assumptions]
- [x] CHK034 - Is the assumption of a single-user, personal-device context documented (no multi-user isolation requirements)? [Assumption, Spec §Assumptions]
- [x] CHK035 - Are any remaining security ambiguities (key masking, storage-unavailable behavior, output sanitization scope) resolved or explicitly deferred with rationale? [Resolved — masking (FR-001a), storage-unavailable (Edge Cases), sanitization (FR-020b), analytics (FR-037)]

## Notes

- **Evaluation (2026-07-01)**: 35/35 pass. Key masking + no-leak (FR-001a), XSS-safe rendering
  (FR-020b), HTTPS transport (Assumptions), storage-unavailable fallback (Edge Cases), and the
  no-analytics/third-party statement (FR-037) are all specified.
- This is a requirements-quality gate, not a penetration test or implementation audit.
