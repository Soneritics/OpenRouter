# Security & Privacy Checklist: OpenRouter Chat Web Application

**Purpose**: Formal release-gate validation of the *quality* of the security and privacy
requirements — API-key storage and lifecycle, sensitive-data handling, untrusted content
rendering, transport, and error exposure. These items test the requirements as written, not
the implementation.
**Created**: 2026-07-01
**Feature**: [spec.md](../spec.md) · Constitution: `.specify/memory/constitution.md`
**Depth**: Formal release gate (thorough, blocking) · **Audience**: PR reviewers / security reviewer

## Requirement Completeness

- [ ] CHK001 - Are requirements defined for where and how the API key is stored when the user opts to save it? [Completeness, Spec §FR-002, §FR-003]
- [ ] CHK002 - Are requirements defined for the not-persisted case (session-only key, never written to durable storage)? [Completeness, Spec §FR-004]
- [ ] CHK003 - Are requirements defined for fully clearing the stored key on "re-enter API key"? [Completeness, Spec §FR-010]
- [ ] CHK004 - Are requirements defined for whether the API key is ever included in logs, telemetry, or error output? [Gap]
- [ ] CHK005 - Are requirements defined for how the key is transmitted (transport security / HTTPS) to OpenRouter? [Gap, Constitution §Technology & Dependency Standards]
- [ ] CHK006 - Are requirements defined prohibiting secrets from being committed to the repository or bundled build artifacts? [Completeness, Constitution §Technology & Dependency Standards]
- [ ] CHK007 - Are requirements defined for rendering untrusted model output safely (no execution of embedded HTML/scripts)? [Gap, Spec §FR-020a, §FR-031]
- [ ] CHK008 - Are requirements defined for handling untrusted content in error messages surfaced to the UI? [Gap, Spec §FR-030]
- [ ] CHK009 - Are requirements defined for the key's visibility in the input field (masking/reveal) on the API-Key screen? [Gap, Spec §FR-001]

## Requirement Clarity

- [ ] CHK010 - Is "saved in local storage" clear about the exact scope (origin-bound, per-browser) and its cross-window implications? [Clarity, Spec §FR-003]
- [ ] CHK011 - Is "clears any locally stored API key" unambiguous about clearing all key copies (persisted and in-memory)? [Clarity, Spec §FR-010]
- [ ] CHK012 - Is the boundary between "session-only" and "persisted" key handling precisely defined? [Clarity, Spec §FR-003, §FR-004]
- [ ] CHK013 - Is "user-friendly error messaging" clear that it excludes raw credentials/sensitive request details? [Ambiguity, Spec §Assumptions, §FR-030]

## Requirement Consistency

- [ ] CHK014 - Are key-clearing requirements on re-enter (FR-010) consistent with the persisted/non-persisted storage rules (FR-003/FR-004)? [Consistency, Spec §FR-003, §FR-004, §FR-010]
- [ ] CHK015 - Is the "no server-side account system, local storage only" assumption consistently reflected across all data-handling requirements? [Consistency, Spec §Assumptions]
- [ ] CHK016 - Are safe-rendering requirements consistent across assistant messages and error surfaces? [Consistency, Spec §FR-020a, §FR-030]

## Acceptance Criteria Quality (Measurability)

- [ ] CHK017 - Can "key is not persisted when unchecked" be objectively verified against a defined storage requirement? [Measurability, Spec §FR-004]
- [ ] CHK018 - Can "key fully cleared on re-enter" be objectively verified (no residual copies)? [Measurability, Spec §FR-010]
- [ ] CHK019 - Are safe-rendering requirements stated as objectively verifiable criteria (e.g., raw HTML disabled)? [Measurability, Gap, Spec §FR-020a]

## Threat & Scenario Coverage

- [ ] CHK020 - Are requirements defined to mitigate XSS via malicious model output rendered in the conversation? [Coverage, Gap, Spec §FR-020a]
- [ ] CHK021 - Are requirements defined for protecting the key against exposure to other origins/tabs beyond the intended cross-window reuse? [Coverage, Gap, Spec §FR-003, §FR-026]
- [ ] CHK022 - Are requirements defined for behavior on a shared/public device (explicit non-persist path and clearing)? [Coverage, Spec §FR-002, §FR-010]
- [ ] CHK023 - Are requirements defined for what data (if any) leaves the browser besides requests to OpenRouter? [Coverage, Gap, Spec §Assumptions]

## Edge Case Coverage

- [ ] CHK024 - Are requirements defined for a corrupted or tampered stored key value? [Edge Case, Gap]
- [ ] CHK025 - Are requirements defined for a rejected/expired key (treated as auth failure, path to re-enter)? [Edge Case, Spec §FR-008, §FR-010]
- [ ] CHK026 - Are requirements defined for local storage being unavailable/disabled (private mode, quota)? [Edge Case, Gap, Spec §FR-003]
- [ ] CHK027 - Are requirements defined to ensure cancelled/errored partial content does not persist sensitive data unexpectedly? [Edge Case, Spec §FR-029, §FR-030a, §FR-033]

## Data Protection & Privacy

- [ ] CHK028 - Are requirements defined limiting conversation data to in-memory only (no durable persistence)? [Completeness, Spec §FR-033]
- [ ] CHK029 - Are requirements defined for what conversation content is transmitted to OpenRouter and bounded by the message-count limit? [Coverage, Spec §FR-025, §FR-032]
- [ ] CHK030 - Are requirements defined regarding third-party/analytics data collection, or is its absence stated? [Gap]
- [ ] CHK031 - Is the privacy expectation that the key never leaves the browser except to authenticate with OpenRouter explicitly stated? [Gap, Spec §Assumptions]

## Dependencies, Assumptions & Ambiguities

- [ ] CHK032 - Is the assumption that local storage is an acceptable store for the API key documented with its risk trade-off? [Assumption, Spec §FR-003]
- [ ] CHK033 - Is the dependency on OpenRouter over a secure transport (HTTPS) documented? [Assumption, Gap]
- [ ] CHK034 - Is the assumption of a single-user, personal-device context documented (no multi-user isolation requirements)? [Assumption, Spec §Assumptions]
- [ ] CHK035 - Are any remaining security ambiguities (key masking, storage-unavailable behavior, output sanitization scope) resolved or explicitly deferred with rationale? [Ambiguity, Gap]

## Notes

- Check items off as the requirement is confirmed present, clear, and testable: `[x]`.
- `[Gap]` = a security/privacy requirement that appears **missing**; add to the spec or
  explicitly exclude with rationale before this gate passes.
- `[Ambiguity]`/`[Conflict]` = requires a spec edit to disambiguate before release.
- This is a requirements-quality gate, not a penetration test or implementation audit.
