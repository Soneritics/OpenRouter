# Feature Specification: OpenRouter Chat Web Application

**Feature Branch**: `001-openrouter-chat-app`

**Created**: 2026-07-01

**Status**: Draft

**Input**: User description: "A chat web-application that uses openrouter.ai" with detailed screen-by-screen requirements for API-Key entry, Splash/loader, Conversation starter, and Conversation screens.

## Clarifications

### Session 2026-07-01

- Q: How should assistant responses render in the conversation view? → A: Stream the response incrementally (token-by-token) into the message bubble as it arrives.
- Q: Can the instruction set be changed during an active conversation, and what does the change affect? → A: Yes — it can be changed mid-chat and the new instruction applies to all subsequent requests (history is not rewritten).
- Q: Should conversation history survive a page reload? → A: No — the conversation is in-memory only for the session; a page reload starts a fresh conversation.
- Q: What should the default value of the messages-to-send control be (range 5–1000)? → A: 100.
- Q: Which models should the dropdowns list? → A: All models returned by OpenRouter, unfiltered.
- Q: How does the selected instruction relate to the message-count (N) limit when building a request? → A: The instruction is always sent as a separate guiding directive; the N-message limit applies only to conversation history.
- Q: If an API error interrupts a response mid-stream, what happens to the already-streamed partial text? → A: Keep the partial text and append the error message (in red) below it.
- Q: After an API error, how should the user recover and continue the conversation? → A: Re-enable the input and restore the just-sent message text into it, so the user can edit, resend, or discard it (no automatic retry).
- Q: How should assistant message content be rendered, and how is untrusted model output kept safe? → A: Render markdown (code blocks, lists, links) with raw HTML disabled/sanitized to prevent XSS; user messages render as plain text.
- Q: How should the API key be handled in the input field and in error/log output? → A: Mask the input (password-style) with a show/hide reveal toggle; never include the key in error messages or logs.
- Q: Should requests have timeouts, and of what kind? → A: No application-imposed timeouts; in-flight chat requests are ended only by the user via the stop/cancel action.
- Q: Should the constitution's accessibility and performance targets be written into this spec as acceptance criteria? → A: Yes — adopt WCAG 2.2 AA (keyboard, visible focus, accessible labels, error not by color alone, error-tint contrast) and Core Web Vitals budgets (LCP < 2.5s, INP < 200ms, CLS < 0.1) as explicit acceptance criteria.
- Q: How should the user find a model in the (potentially hundreds-long) unfiltered model dropdown? → A: A searchable/type-to-filter combobox over the full unfiltered list, with recently-used models pinned at the top.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start and hold a conversation with a chosen model (Priority: P1)

A user opens the application, provides their OpenRouter API key, waits for the available
models to load, starts a new conversation by typing an opening message, and then exchanges
messages back and forth with the selected AI model.

**Why this priority**: This is the core value of the product. Without the ability to enter a
key, reach a working model list, and hold a conversation, the application delivers nothing.
It is the smallest end-to-end slice that is independently usable.

**Independent Test**: Provide a valid API key, confirm the model list loads, type an opening
message on the conversation starter screen, and verify a response from the selected model
appears in the conversation view and that follow-up messages continue the conversation.

**Acceptance Scenarios**:

1. **Given** no API key is stored, **When** the user opens the app, **Then** the API Key
   screen is shown and the user cannot proceed until a key is entered.
2. **Given** a valid API key has just been entered, **When** the app advances, **Then** the
   splash/loader screen appears and retrieves the list of available models.
3. **Given** the models have loaded, **When** the conversation starter screen is shown,
   **Then** the greeting "I'm the genie in a virtual bottle", an input field with the
   placeholder "What do you want to talk about, today?", a model dropdown, and an
   instructions dropdown are all displayed.
4. **Given** the user has typed a message on the conversation starter screen, **When** the
   user presses Enter, **Then** the conversation screen opens and the message is sent to the
   selected model.
5. **Given** the user is in a conversation, **When** the model returns a response, **Then**
   the user message and the model response are shown as visually distinct entries.
6. **Given** a response has been received, **When** the user types and sends another message,
   **Then** the conversation continues with the new exchange appended.

---

### User Story 2 - Persist API key and preferences across windows (Priority: P2)

A returning user (or a user opening a second browser window) does not have to re-enter their
API key or reconfigure their preferred model and instruction set, because these were saved
locally on their previous visit.

**Why this priority**: Removes repeated setup friction and makes the app feel like a real,
returning-user product. It builds directly on P1 but is not required for a first working
session.

**Independent Test**: Enter an API key with the "save" option enabled, choose a model and an
instruction set, close and reopen the app (or open a new window), and verify the key is
loaded automatically, the model list loads without re-entry, and the previously chosen model
and instruction set are preselected.

**Acceptance Scenarios**:

1. **Given** the API Key screen, **When** the user enters a key with the "save API key"
   checkbox checked, **Then** the key is stored locally and reused on the next visit.
2. **Given** the API Key screen, **When** the user enters a key with the checkbox unchecked,
   **Then** the key is used for the session but not persisted for future visits.
3. **Given** a stored API key exists, **When** the user opens the app, **Then** the API Key
   screen is skipped and the splash/loader screen runs automatically.
4. **Given** the user previously selected a model, **When** the conversation starter screen
   loads, **Then** that model is preselected in the model dropdown.
5. **Given** the user previously selected an instruction set, **When** the conversation
   starter screen loads, **Then** that instruction set is preselected; otherwise
   "No instructions" is preselected.
6. **Given** a conversation session is open, **When** the user changes stored preferences in
   another window, **Then** the dropdown selections in the already-open session remain
   unchanged.

---

### User Story 3 - Recover from connection and API errors (Priority: P2)

When the app cannot reach OpenRouter or an API call fails, the user is clearly informed and
given straightforward ways to recover — retry, re-enter a key, or cancel an in-flight
request.

**Why this priority**: Network and key failures are common and, if unhandled, make the app
appear broken. Reliable recovery is essential for real-world use but layers on top of the
core happy path.

**Independent Test**: Simulate a failed model load and verify the error message plus retry
and re-enter-key buttons appear and behave correctly; simulate an API error during a
conversation and verify it is shown distinctly; start a request and cancel it, verifying the
result is discarded.

**Acceptance Scenarios**:

1. **Given** the splash/loader screen is retrieving models, **When** the connection fails,
   **Then** an error message is shown together with a "retry" button and a "re-enter API
   key" button.
2. **Given** the model-load error screen, **When** the user clicks "retry", **Then** the app
   attempts to load the models again.
3. **Given** the model-load error screen, **When** the user clicks "re-enter API key",
   **Then** any locally stored API key is cleared and the app returns to the API Key screen.
4. **Given** the user is awaiting a response, **When** an API error occurs, **Then** the
   error is displayed in a distinct error color (a red tint) within the conversation.
5. **Given** a message has been sent and a response is awaited, **When** the user clicks the
   "stop" button, **Then** the request is cancelled immediately, any output received after
   cancellation is discarded, and the input field is re-enabled.

---

### User Story 4 - Tune conversation context and switch models mid-chat (Priority: P3)

During an ongoing conversation the user can change which model answers, keep their chosen
instruction set, and control how many prior messages are sent along with each new request.

**Why this priority**: These controls improve quality and cost management but are refinements
on top of a working conversation. The app is usable without them.

**Independent Test**: In an open conversation, change the model in the dropdown and verify the
next response comes from the newly selected model; open the message-count control and adjust
it within the allowed range; confirm the instruction set stays as selected.

**Acceptance Scenarios**:

1. **Given** an open conversation, **When** the user selects a different model from the
   dropdown, **Then** subsequent messages are sent to the newly selected model.
2. **Given** an open conversation, **When** the user opens the message-count control, **Then**
   a slider appears allowing a value between 5 and 1000, shown as a number on a button.
3. **Given** the message-count control is set to N, **When** a new message is sent, **Then**
   at most the N most recent messages of the conversation are included in the request.
4. **Given** a message is being sent and a response awaited, **When** the request is
   in flight, **Then** the text input is disabled until the response completes, errors, or
   is cancelled.

---

### Edge Cases

- **Empty message submit**: Pressing Enter with an empty or whitespace-only input does not
  start or send a message.
- **Invalid or unauthorized API key**: A key that is rejected by OpenRouter is treated as a
  connection/authorization failure on the loader screen, offering retry and re-enter-key.
- **Empty model list**: If OpenRouter returns no usable models, the user is informed and
  offered retry / re-enter key rather than reaching a starter screen with an empty dropdown.
- **Previously selected model no longer available**: If a saved model is not in the current
  list, the app falls back to a valid default and does not error.
- **Cancellation race**: If a response completes at almost the same moment the user cancels,
  the cancelled response content is discarded and never shown or reused in later requests.
- **Mid-stream error vs cancellation**: Partial text from a response interrupted by an API
  error is retained (with the error appended), whereas partial output arriving after a user
  cancellation is discarded — the two cases are handled differently on purpose.
- **Message-count larger than history**: If the configured count exceeds the number of
  messages so far, all available messages are sent without error.
- **Multiple windows / tabs**: Changing stored preferences in one window must not retroactively
  change the dropdown selections of another already-open conversation session.
- **Instruction set default**: When no instruction set has ever been selected, "No
  instructions" is the active default.
- **Stale recently-used models**: Recently-used model ids that are absent from the current
  model list are omitted from the pinned entries and do not cause an error.
- **Duplicate/malformed model entries**: Duplicate or malformed entries in the returned model
  list need not be shown; they may be excluded without error (FR-013c).
- **Unparseable stream line**: If a streamed data line cannot be parsed, the raw line is not
  shown; an error indicating the line could not be parsed is shown instead (FR-030c).
- **Local storage unavailable**: If local storage cannot be read or written (e.g. private
  mode or quota exceeded), the app falls back to session-only behavior — the user may still
  enter a key and use the app for the session, but preferences are not persisted.

## Requirements *(mandatory)*

### Functional Requirements

**API Key screen**

- **FR-001**: The system MUST require an OpenRouter API key before any model loading or
  conversation can occur, and MUST block progress until a non-empty key is provided.
- **FR-001a**: The system MUST mask the API key input by default (password-style) and provide
  a show/hide toggle to reveal it. The API key MUST NOT appear in any error message, log, or
  telemetry output.
- **FR-002**: The system MUST present a checkbox allowing the user to choose whether the API
  key is saved to local browser storage.
- **FR-003**: When the save option is enabled, the system MUST persist the API key in local
  storage so it is available across browser windows and future visits.
- **FR-004**: When the save option is disabled, the system MUST use the key for the current
  session only and MUST NOT persist it.
- **FR-005**: When a stored API key exists, the system MUST skip the API Key screen and
  proceed directly to the splash/loader screen.

**Splash / loader screen**

- **FR-006**: After an API key is provided or loaded, the system MUST display a loading
  indicator while retrieving the list of available models from OpenRouter.
- **FR-007**: On successful retrieval, the system MUST advance to the conversation starter
  screen.
- **FR-008**: On failure to retrieve models (including connection failure or rejected key),
  the system MUST show an error message with a "retry" button and a "re-enter API key"
  button.
- **FR-009**: The "retry" button MUST re-attempt model retrieval using the current API key.
- **FR-010**: The "re-enter API key" button MUST clear any locally stored API key and return
  the user to the API Key screen.

**Conversation starter screen**

- **FR-011**: The system MUST display the greeting text "I'm the genie in a virtual bottle".
- **FR-012**: The system MUST display a message input field with the placeholder
  "What do you want to talk about, today?".
- **FR-013**: The system MUST display a searchable model combobox listing the available models
  retrieved from OpenRouter. All models returned by OpenRouter MUST be listed, unfiltered.
- **FR-013a**: The model dropdown MUST be a searchable, type-to-filter combobox over the full
  unfiltered model list, and MUST pin recently-used models at the top of the list for quick
  selection. The search MUST be keyboard-operable and accessible (WCAG 2.2 AA).
- **FR-013b**: The system MUST maintain a short list of recently-used model ids (most-recent
  first) in local storage to drive the pinned entries in FR-013a.
- **FR-013c**: The system MAY exclude duplicate or malformed model entries from the list; such
  invalid entries do not have to be shown, and their exclusion MUST NOT cause an error.
- **FR-014**: The system MUST display a dropdown titled "instructions" whose options are
  loaded from a static, provided configuration of named instruction texts.
- **FR-015**: The instructions configuration MUST be provided as an editable static
  definition and MUST include, at minimum, an initial set (e.g. "Clown" and "Researcher") as
  illustrative defaults.
- **FR-016**: The instructions dropdown MUST always include a "No instructions" option, which
  is the default when no instruction set was previously selected.
- **FR-017**: The model combobox MUST preselect the previously selected model when one is
  stored, and MUST persist the chosen model to local storage.
- **FR-018**: The instructions dropdown MUST preselect the previously selected instruction
  set when one is stored, and MUST persist the chosen instruction set to local storage.
- **FR-019**: When the user types a message and presses Enter, the system MUST open the
  conversation screen and send the message to the selected model, applying the selected
  instruction text (if any) as the model's guiding instruction.

**Conversation screen**

- **FR-020**: The system MUST display the full conversation, with user-sent messages visually
  distinct from received (model) messages.
- **FR-020a**: The system MUST render model responses by streaming them incrementally
  (token-by-token) into the message bubble as content arrives, rather than only after the
  full response completes.
- **FR-020b**: The system MUST render assistant message content as markdown (including code
  blocks, lists, and links) with raw/embedded HTML disabled or sanitized so that untrusted
  model output cannot execute scripts (XSS). User messages render as plain text.
- **FR-021**: The system MUST provide a message input field at the bottom of the screen for
  the user to type responses.
- **FR-022**: The system MUST provide, at the bottom of the screen, a model combobox showing
  the currently selected model, allowing the model to be changed mid-conversation. It MUST use
  the same searchable, recently-used-pinned behavior as FR-013a.
- **FR-023**: The system MUST provide, at the bottom of the screen, an "instructions" dropdown
  showing the instruction set selected earlier.
- **FR-023a**: The system MUST allow the instruction set to be changed during an active
  conversation; the newly selected instruction applies to all subsequent requests and does
  not rewrite or alter earlier messages in the conversation.
- **FR-024**: The system MUST provide a control showing the number of recent conversation
  messages to include in each API request; the control MUST display only the number as a
  button, and clicking it MUST reveal a slider ranging from 5 to 1000. The control MUST
  default to 100 when no value has been set.
- **FR-025**: For each request, the system MUST include no more than the configured number of
  most-recent conversation messages.
- **FR-025a**: The selected instruction (when not "No instructions") MUST always be included in
  each request as a separate guiding directive; the message-count limit in FR-025 applies only
  to conversation history and MUST NOT cause the instruction to be dropped.
- **FR-026**: The dropdown selections shown in an active conversation session MUST remain
  fixed for that session and MUST NOT change if local storage is later modified by another
  window/tab.
- **FR-027**: While a response is awaited, the system MUST disable the text input so its
  contents cannot be changed until the response completes, errors, or is cancelled.
- **FR-028**: While a response is awaited, the system MUST display a "stop" button that, when
  clicked, immediately cancels the in-flight request.
- **FR-029**: On cancellation, the system MUST discard any output received after the cancel
  action so it is never displayed nor included in any future request, and MUST re-enable the
  text input immediately.
- **FR-030**: When an API error occurs during a conversation, the system MUST display the
  error in a distinct error color (a red tint) so it is clearly recognizable as an error.
- **FR-030a**: If an API error interrupts a response after partial content has already
  streamed in, the system MUST preserve the already-streamed partial text and append the
  error notice (in the error color) below it. The retained partial text MAY be included as
  prior context in subsequent requests.
- **FR-030b**: After an API error, the system MUST re-enable the message input and restore the
  just-sent message text into the input field, allowing the user to edit, resend, or discard
  it. The system MUST NOT automatically retry the failed request.
- **FR-030c**: If a streamed data line cannot be parsed, the system MUST NOT display the raw
  unparseable line. Instead it MUST show an error (in the error color) indicating that a line
  of the response could not be parsed.

**Cross-cutting**

- **FR-031**: The conversation starter and conversation screens MUST present a look and feel
  comparable to well-known chat assistants (e.g. ChatGPT and Claude).
- **FR-032**: The system MUST send prior conversation context to the model so that responses
  account for earlier messages, bounded by the configured message count.
- **FR-032a**: The system MUST NOT impose an application-level timeout on requests. An in-flight
  chat request ends only on natural completion, an API/network error, or the user's stop/cancel
  action (FR-028/FR-029). (Underlying browser/network timeouts, if any, surface via the normal
  error paths.)
- **FR-033**: The system MUST keep conversation history in memory for the active session only;
  reloading or closing the page MUST discard the conversation and start fresh (no persistence
  of message history).
- **FR-034**: The application MUST meet WCAG 2.2 AA accessibility across all screens: all
  interactive controls (inputs, dropdowns, the message-count slider, stop/retry/re-enter
  buttons, and the save-key checkbox) MUST be fully keyboard-operable with a visible focus
  indicator and an accessible name/label. Streaming assistant output MUST be announced to
  assistive technology (e.g. via a live region), and error states MUST be conveyed by more
  than color alone (icon and/or text in addition to the red tint).
- **FR-035**: The application MUST meet the following performance budgets on a mid-tier device
  over a typical connection: Largest Contentful Paint < 2.5s, Interaction to Next Paint < 200ms,
  and Cumulative Layout Shift < 0.1. Token streaming MUST render incrementally without blocking
  the UI, and non-critical screens SHOULD be code-split/lazy-loaded to stay within the budgets.
- **FR-036**: The application MUST be responsive from mobile to desktop breakpoints, with the
  bottom-anchored input and controls remaining usable on small screens, and MUST support
  browser zoom/reflow without loss of content or function per WCAG 2.2 AA.
- **FR-037**: The application MUST NOT collect analytics or send any user data to third parties.
  The only outbound network communication is with OpenRouter, using the user-supplied API key.
- **FR-038**: When transitioning between screens, the system MUST move keyboard focus to the
  newly presented screen and MUST render the transition smoothly with a transition effect. The
  transition effect MUST respect the user's `prefers-reduced-motion` setting, reducing or
  disabling the motion when reduced motion is preferred (focus still moves to the new screen).

### Key Entities *(include if feature involves data)*

- **API Key**: The user's OpenRouter credential. May be held for the session only or
  persisted in local storage based on the user's choice; can be cleared on re-entry.
- **Model**: An AI model available through OpenRouter, identified by name/id and shown in the
  model dropdowns. The most recently chosen model is persisted.
- **Instruction Set**: A named guiding instruction text from a static configuration (plus the
  built-in "No instructions" option). The most recently chosen set is persisted.
- **Conversation**: An ordered sequence of user and model messages within a session, used to
  build context for subsequent requests.
- **Message**: A single entry in a conversation, attributed to either the user or the model,
  or representing an error notice.
- **User Preferences**: Locally stored selections — API key (optional), last selected model,
  last selected instruction set, and a short recently-used model list (most-recent first) used
  to pin models at the top of the searchable model dropdown.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A first-time user can go from entering a valid API key to sending their first
  message and seeing a response in under 60 seconds (excluding model response latency).
- **SC-002**: A returning user with a saved key reaches the conversation starter screen
  without re-entering their key or reselecting their preferred model or instruction set in
  100% of visits where valid stored preferences exist.
- **SC-003**: When a model load fails, 100% of the time the user is presented with both a
  retry option and a re-enter-key option rather than a dead-end error.
- **SC-004**: When a user cancels an in-flight request, no cancelled response content ever
  appears in the conversation or in any subsequent request, verified across repeated
  cancellation tests.
- **SC-005**: Users can identify an error message versus a normal reply on first glance, with
  at least 95% correct identification in usability checks, due to the distinct error color.
- **SC-006**: Users can change the answering model mid-conversation and have the next
  response come from the newly chosen model in 100% of attempts.
- **SC-007**: The message-count control only ever permits values between 5 and 1000
  inclusive, with no way to exceed those bounds.
- **SC-008**: All interactive controls are operable by keyboard alone with a visible focus
  indicator, and every control exposes an accessible name — verified against WCAG 2.2 AA with
  no critical violations.
- **SC-009**: Error states are distinguishable without relying on color alone (icon and/or
  text present), and text/error-tint contrast meets WCAG 2.2 AA (≥ 4.5:1 for normal text).
- **SC-010**: On a mid-tier device over a typical connection, the app meets LCP < 2.5s,
  INP < 200ms, and CLS < 0.1; assistant output streams incrementally without freezing the UI.

## Assumptions

- The application is a browser-based web application; all persistence uses the browser's
  local storage, and there is no server-side account system.
- A single active conversation per session is in scope; conversation history persistence
  across reloads and multi-conversation management are out of scope for this version.
- The static instruction configuration is maintained by developers; a starter set including
  "Clown" and "Researcher" is provided, and "No instructions" is always available.
- Model responses are streamed incrementally (token-by-token) into the UI (see FR-020a); the
  cancel behavior relies on responses arriving in parts, and any parts arriving after
  cancellation are discarded.
- Standard, user-friendly error messaging is acceptable; specific OpenRouter error wording
  does not need to be reproduced verbatim. All HTTP error responses (including rate-limiting /
  429 and other non-2xx statuses) are surfaced via the standard error path — the load-error
  screen for model retrieval (FR-008) and the in-conversation error notice for chat requests
  (FR-030), with the API key never included in the message.
- Assistant markdown is rendered with a sanitizing renderer that disables raw HTML by default
  (FR-020b); no additional HTML allow-list is configured for this version.
- No broad reduced-motion handling is required for this version — motion effects (streaming,
  loaders, tooltips) are intentionally in scope without a reduced-motion variant — with one
  exception: the screen-transition effect MUST honor `prefers-reduced-motion` per FR-038.
- No optional attribution headers (e.g. HTTP-Referer / X-Title) are sent to OpenRouter; only the
  Authorization header carrying the user-supplied API key is required.
- Communication with OpenRouter occurs over HTTPS; the API key is transmitted only to
  authenticate with OpenRouter and never sent to any other origin.
- The message input on both starter and conversation screens is submitted via the Enter key;
  empty/whitespace-only submissions are ignored. Shift+Enter inserts a newline without
  submitting.
- "Look and feel similar to ChatGPT and Claude" refers to a familiar chat layout (distinct
  user/assistant bubbles, bottom-anchored input, clean minimal styling), not a pixel-exact
  copy of any proprietary design.
- Requires network access to OpenRouter's public API using the user-supplied key.
