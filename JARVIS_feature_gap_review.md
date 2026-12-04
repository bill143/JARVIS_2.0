# JARVIS_2.0 — Feature Gap and Comparative Review

**Prepared for:** JARVIS_2.0 architecture and implementation planning  
**Source reviewed:** JARVIS Endpoint Catalog, repository structure, specifications, and comparable open-source assistant systems  
**Purpose:** Identify missing capabilities and established implementations that can serve as design references.

---

## Executive summary

The JARVIS endpoint catalog is unusually comprehensive for a personal AI system. It defines more safety, privacy, memory, approval, and lifecycle controls than many comparable projects. The largest remaining gaps are in user interaction, desktop/mobile integration, proactive behavior, attachment and multimodal handling, workflow authoring, provider capability routing, and long-term operational semantics.

The catalog should be treated as a capability map, not yet as an implementation specification. Before implementation, Claude Code should:

1. Consolidate the duplicate OJ and GM servers.
2. Define shared typed contracts for turns, sessions, agents, actions, and artifacts.
3. Add explicit state machines for turns, voice sessions, memory writes, approvals, and uncertain actions.
4. Give every destructive, external, or consequential operation an approval and audit path.
5. Add offline, retry, timeout, cancellation, and provider-degradation behavior to the core architecture.

---

## 1. Areas already stronger than many comparable repositories

- Central SafetyGate concept spanning MCP, browser, GUI, code, skills, triggers, and inbound actions.
- Explicit Bill-specific approval for consequential operations.
- Privacy controls for camera, screen, microphone, cloud audio, speaker, and memory writes.
- Memory provenance, classes, forgetting, backups, restore verification, and deletion propagation.
- Rollout stages from mock to sandbox, browser, connector, and GUI.
- Audit-failure fail-close behavior.
- Hardware and cost-aware model routing concepts.
- Offline acceptance tests for individual phases.
- Text, voice, vision, memory, artifacts, agents, channels, and connectors in one roadmap.

---

## 2. Missing features or functions

### P0 — Core interaction and session model

#### Conversation turn lifecycle

Add a formal turn state machine:

- `queued`
- `running`
- `streaming`
- `waiting_for_approval`
- `succeeded`
- `partial`
- `cancelled`
- `timed_out`
- `error`

Each turn should contain:

- Stable turn ID.
- Session ID.
- Start, deadline, and completion timestamps.
- Provider, model, route, and provider request ID.
- Budget limit and actual usage.
- Partial result and cancellation reason.
- Provenance for every tool, source, and memory record used.
- Idempotency key for side-effecting operations.

Add endpoints or module operations for:

- `GET /v1/turns/{turn_id}`
- `POST /v1/turns/{turn_id}/cancel`
- `POST /v1/stop`
- Turn replay.
- Turn resume after reconnect.

#### Conversation branching

Support:

- Editing a prior message.
- Regenerating a response.
- Creating a sibling branch.
- Switching branches.
- Comparing branches.
- Restoring a checkpoint.
- Forking a session into a project or agent task.

Branch metadata should preserve the original turn graph and must not silently mutate earlier sessions.

#### Attachments

Add a shared attachment contract for chat, voice, vision, research, and agents:

- Stable attachment ID.
- MIME type and size.
- Source and provenance.
- Upload and download status.
- Extraction status.
- Redacted or original representation.
- Expiry and retention.
- Sensitive-data classification.
- Content hash.

Support preview, extraction, OCR, text export, deletion, and attachment-specific consent.

#### Chat UX state

Track and expose:

- Draft state.
- Editing state.
- Generating state.
- Waiting for approval.
- Source retrieval state.
- Tool execution state.
- Partial output.
- Interrupted output.
- Retry state.

### P0 — Offline and resilience model

Add a common offline contract:

- Component health: available, degraded, unavailable, paused.
- Cloud and local provider availability.
- Offline queue state.
- Queued side-effect status.
- Retry count and next retry time.
- Last successful heartbeat.
- Degraded mode.
- Sync conflict status.
- Data-loss warnings.

Define behavior for:

- Network disconnection.
- Provider timeout.
- Partial provider output.
- Unknown tool result after timeout.
- Database unavailable.
- Vector database unavailable.
- Audit database unavailable.
- Key missing or expired.
- Reconnect without duplicate side effects.

Memory, queues, research, and agent jobs must obey the same idempotency rules.

### P1 — Desktop and client shell

The existing Tauri frontend should gain explicit desktop capabilities:

- Global hotkey.
- Start-at-login.
- System tray icon.
- Tray status and quick actions.
- Native notifications.
- Notification quiet mode.
- Clipboard copy/paste integration.
- Clipboard privacy controls.
- Active-window context, opt-in only.
- Desktop audio-device selection.
- Open a conversation or workspace from deep links.
- Wake/lock detection.
- App update state and rollback.
- Offline status in the shell.
- First-run consent and permission checklist.

Do not collect clipboard or window context unless it is explicitly enabled.

### P1 — Workspaces and projects

Add a workspace abstraction containing:

- Name and description.
- Persona override.
- Memory namespaces.
- Connector scope.
- Tool allowlist.
- File/artifact directory.
- Budget.
- Privacy state override or inherited state.
- Agent configuration.
- Workflow configuration.
- Retention policy.

Include endpoints or services for workspace create/read/update/archive/delete, context export, and workspace migration.

### P1 — Proactive behavior

Add a proactive assistance subsystem separate from nudges:

- Scheduled heartbeat checks.
- Repeated-task detection.
- Follow-up recommendations.
- Calendar conflict reminders.
- Email triage reminders.
- Open-task reminders.
- Missed reminder and retry handling.
- “Done, ignored, dismissed, or snoozed” outcomes.
- Per-channel delivery rules.
- Quiet hours.
- Never interrupt active speech.
- Every proposed action is subject to the privacy state and SafetyGate.

Every trigger should declare:

- Why it fired.
- Data sources used.
- Proposed action.
- Approval requirement.
- Data destination.
- Retention period.
- Next allowed run time.

### P2 — Channels and communication

Extend beyond send/receive:

- Thread replies.
- Editing or deleting sent messages where supported.
- Reactions and typing indicators.
- Attachment send/receive.
- Read-state handling.
- Channel capability discovery.
- Per-channel least-privilege scopes.
- Per-channel rate limits.
- Message deduplication.
- Delivery state: accepted, sent, delivered, failed, unknown.
- Contact identity verification.
- Inbound link and attachment scanning.
- Quoted-message provenance.

Inbound email/SMS/webhooks must always enter as untrusted content.

### P2 — Credential and account lifecycle

Define the full lifecycle for OAuth and API credentials:

- Connect.
- Verify.
- Refresh.
- Scope expansion.
- Scope removal.
- Expiry warning.
- Reauthorization.
- Revocation.
- Rotation.
- Propagation report.
- Provider outage state.
- Account mismatch detection.

Never return secret values to clients.

### P2 — Provider and model routing

Add a provider capability registry containing:

- Verified model ID.
- Provider.
- SDK or OpenAI-compatible interface.
- Verification date and source URL.
- Context length.
- Structured-output support.
- Vision support.
- Audio support.
- Tool-call support.
- Streaming support.
- Regional or data-retention information.
- Cost estimate.
- Latency class.
- Availability.

Add routing policies for:

- Cost.
- Latency.
- Privacy.
- Tool support.
- Document size.
- Vision.
- Reliability.
- Explicit user model selection.
- Automatic fallback.
- Same-task fallback equivalence.

Routing decisions should be visible and explainable through `/routing/plan` and a turn’s provenance.

### P2 — Voice session model

Add a formal voice session contract:

- `off`, `paused`, `listening`, `thinking`, `speaking`, `error`.
- Wake-word state.
- VAD state and confidence.
- Turn taking.
- Barge-in confidence.
- Echo cancellation.
- Noise suppression.
- Language and locale.
- Participant/speaker identity.
- Device selection.
- Cloud transcription opt-in.
- Transcript retention.
- Reconnect policy.
- No automatic resume after mute or disconnect.

All avatar state must derive from the real voice/session state and never claim listening while the microphone is off.

### P2 — Multimodal and screen context

Normal chat should support:

- Images.
- PDFs.
- Tables.
- Office documents.
- Screen observations.
- Recent vision observations.
- Audio clips.
- Short video clips.

Each multimodal input should record:

- Capture source.
- Capture time.
- Redaction state.
- Consent state.
- Cloud transmission state.
- Provenance.
- Retention.

OCR text must be treated as untrusted content and cannot modify persona, privacy, permissions, or approvals.

### P2 — Skill and plugin packaging

Add a complete skill lifecycle:

- Manifest.
- Source and publisher.
- Signed package hash.
- Version dependencies.
- Permission manifest.
- Data destinations.
- Network domains.
- Filesystem scope.
- Tool requirements.
- Preview.
- Approval.
- Install.
- Enable.
- Pause.
- Update.
- Revoke.
- Rollback.
- Uninstall.
- Sandbox test.

Skills should never be able to alter their own permissions after approval.

### P2 — Workflow authoring

Add workflow primitives:

- Trigger.
- Prompt.
- Model.
- Retrieval.
- Tool.
- Conditional branch.
- Parallel branch.
- Human approval.
- Result merge.
- Loop limit.
- Timeout.
- Retry policy.
- Rollback or compensation.
- State checkpoint.
- Test fixture.
- Version.

Add workflow dry-run, visual preview, execution trace, cancellation, replay, and artifact output.

### P3 — Evaluation and development workflow

Add:

- Named datasets.
- Golden test cases.
- Prompt/model/route comparisons.
- Per-claim citation checks.
- Tool-call correctness checks.
- Safety and privacy test cases.
- Latency, token, and cost baselines.
- Regression alerting.
- Release gate configuration.
- Signed evaluation evidence.
- Deterministic mock provider fixtures.
- Replay from a stored trace.

### P3 — Data lifecycle and portability

Add a data-lifecycle registry:

- Data class.
- Source.
- Storage location.
- Encryption state.
- Creator.
- Owner.
- Retention.
- Expiry.
- Backup policy.
- Export policy.
- Deletion scope.
- Provider mirror status.

Support full account export/import with:

- Schema version.
- Checksums.
- Included/excluded secrets.
- Persona and settings.
- Memories.
- Artifacts.
- Connectors metadata.
- Workspaces.
- Audit data policy.
- Import verification.
- Conflict resolution.

### P3 — SDK and interoperability

Provide:

- Python SDK.
- TypeScript SDK.
- OpenAI-compatible client behavior.
- Typed streaming events.
- Typed action and approval events.
- Webhook signatures and replay protection.
- Schema version negotiation.
- Capability discovery.
- Mock transport.
- Example applications.

### P3 — Mobile and cross-device

Consider:

- Mobile client.
- Push notifications.
- Background wake where permitted.
- Local/remote session handoff.
- Encrypted cross-device sync.
- Device authorization.
- Device revocation.
- Remote stop.
- Low-bandwidth mode.
- Offline conversation queue.

---

## 3. Comparable repositories and better implementations

### OpenClaw

OpenClaw provides better established patterns for:

- A shared gateway across many messaging channels.
- Telegram, WhatsApp, Discord, Slack, iMessage, Signal, and web chat adapters.
- Persistent editable memory.
- Heartbeat-style proactive checks.
- Plugin/skill extensibility.
- Unified local-agent interaction across chat applications.

Its channel and heartbeat model should inform JARVIS, while JARVIS should preserve stronger SafetyGate and privacy restrictions.

### Letta / MemGPT-style systems

Use Letta-style patterns for:

- Explicit recall versus archival memory.
- Agent-managed memory retrieval.
- Memory insertion, deletion, and search.
- Session and archival context boundaries.
- Memory-editing tools.

JARVIS should retain user confirmation for promotion and keep privacy state separate from memory behavior.

### Dify

Use Dify-style patterns for:

- Visual workflows.
- Application and prompt templates.
- Retrieval application assembly.
- Dataset-based evaluation.
- Observability and application logs.
- Third-party app/catalog experience.

JARVIS should avoid making workflows bypass approval or SafetyGate controls.

### OpenHands

Use OpenHands-style patterns for:

- Coding-agent workspace lifecycle.
- Planning, patching, testing, and review traces.
- Terminal and browser sandbox integration.
- Agent checkpoints and replay.
- Structured event timelines.
- Workspace diffs and result artifacts.

JARVIS already has better architectural intentions around approval, but OpenHands has more mature execution mechanics.

### LiveKit and voice-agent frameworks

Use established voice-agent patterns for:

- Turn-taking.
- Participant-aware sessions.
- Streaming STT and TTS.
- VAD and barge-in.
- Echo cancellation.
- Noise suppression.
- Reconnection.
- Connection and latency metrics.

JARVIS should implement these behind a privacy-aware voice session service rather than as a single WebSocket endpoint.

### MCP ecosystems

Use MCP-style concepts for:

- Typed tool and resource discovery.
- Capability schemas.
- Host/client/server separation.
- Structured sampling and elicitation.
- Authorization and capability metadata.

JARVIS must retain a central gate around every MCP operation. MCP discovery should not be an implicit side-effect approval mechanism.

### Browser-use and Playwright-agent ecosystems

Use these projects for:

- DOM and accessibility-tree grounding.
- Tab and iframe isolation.
- Session replay.
- Persistent browser profiles.
- Download and upload handling.
- Request and redirect tracing.
- Domain allowlists.
- Browser visual evidence capture.

JARVIS should add stricter consent, redaction, and approval than typical browser agents.

---

## 4. Recommended architecture consolidation

### One public API family

Do not expose GM and OJ as independent public contracts. Establish one `/v1` API:

- `/v1/health`
- `/v1/status`
- `/v1/chat/completions`
- `/v1/sessions`
- `/v1/persona`
- `/v1/memory/*`
- `/v1/budget`
- `/v1/privacy/*`
- `/v1/voice/*`
- `/v1/vision/*`
- `/v1/actions/*`
- `/v1/connectors/*`
- `/v1/artifacts/*`

OJ and GM may remain internal implementations, but they should not create separate public feature semantics.

### One WebSocket conversation stream

Choose one of:

- `/v1/chat/stream`
- `/realtime/chat`

Keep `/v1/chat/completions` for OpenAI-compatible requests and use the selected WebSocket for realtime streaming.

### One memory manager

GM `/memory/*` and OJ `/v1/memory/*` should be consolidated into one memory service with:

- Shared schemas.
- One storage backend abstraction.
- Shared pause behavior.
- Shared forget propagation.
- Shared backup and restore process.
- One provenance model.
- One retention policy.

### One auth service

GM `/auth/*` and OJ `/login` should merge into one session and API-key service.

### One budget service

OJ `/v1/budget` and GM `/cost/*` should merge into one cost and resource budget system.

### One SafetyGate

Every side-effecting operation should call the same gate:

- Local tools.
- MCP tools.
- Browser actions.
- GUI actions.
- Code execution.
- Skills.
- Triggers.
- Scheduled jobs.
- Agent runs.
- Channel sends.
- Email send.
- Calendar writes.
- Connector writes.
- Memory promotion.
- Artifact cleanup.

Unknown operations must deny by default.

---

## 5. Highest-priority implementation backlog

### Immediate P1 additions

1. Shared typed schemas and capability boundary.
2. Turn/session state machine and global stop.
3. Single chat WebSocket and OpenAI-compatible endpoint.
4. Conversation cancellation and partial-result semantics.
5. One memory service and one budget service.
6. One auth service.
7. Desktop tray/hotkey/status controls.
8. Attachments and file provenance.
9. Offline/degraded/unavailable state contract.
10. Provider capability registry and fallback routing.
11. Idempotency keys and uncertain-result handling.
12. Phase 1 acceptance tests.

### Before enabling side-effecting agents

1. SafetyGate implementation.
2. Approval detail hashing.
3. Audit-failure fail closed.
4. Sandbox allowlists.
5. Credential security review.
6. Trigger and scheduled-job privacy rechecks.
7. Agent retry and stop semantics.
8. Channel send routing through SafetyGate.
9. Dead-letter and uncertain-result queues.
10. End-to-end offline safety tests.

### Before Release 1 completion

1. Complete ECHO model verification and `/v1/models` data.
2. Provider health and liveness checks.
3. Request logging with redaction.
4. Voice VAD and barge-in.
5. Wake word after explicit voice-mode opt-in.
6. Privacy and data-flow display.
7. Working model-selection settings.
8. Real setup and environment checks.
9. No-secret `.env.example`.
10. Release 1 redaction and audit verification.

---

## 6. Document and specification corrections

The catalog should clarify:

- Whether `GET /v1/models` is local Ollama, ECHO aliases, or a combined list.
- Whether a `POST /v1/chat/completions` request can specify workspace, persona, privacy, or turn budget overrides.
- Whether voice and vision modes share the same privacy pause state.
- Whether `/v1/stop` cancels side effects already executed or only prevents the next step.
- Whether memory-write pause blocks inbound writes, local writes, promoted facts, and queued retries.
- Whether artifact cleanup and deletion are side-effecting and approval-required.
- Whether `/v1/research` live-source access is one approval or a per-step approval.
- Whether calendar/email drafts are stored in artifacts or memory.
- Which fields in session logs are redacted and which are exportable.
- What constitutes a verified model ID and SDK.
- What is an identity, a profile, a workspace, and a session.

These distinctions should be resolved before route names are finalized.

---

## 7. Claude Code instruction

Claude Code should begin implementation in this order:

1. Read `GAP_REPORT.md`, the endpoint catalog, and relevant build specifications.
2. Reconcile all route and schema duplicates.
3. Create shared Pydantic contracts under `src/schemas.py` or an equivalent package.
4. Implement turn and session state machines before adding new UI features.
5. Implement one MemoryManager with a fail-loud storage abstraction.
6. Implement one auth/session service.
7. Implement one budget and telemetry service.
8. Implement the SafetyGate before enabling side-effecting tools or connectors.
9. Add desktop voice/privacy controls after core turn and privacy contracts exist.
10. Build offline acceptance tests before live integrations.
11. Replace fabricated or alias model names with provider-verification records.
12. Add route/API consistency tests and deprecation mappings for duplicate endpoints.
13. Do not infer approval; present exact action details and require explicit approval for side effects.
14. Do not silently fall back to a host, provider, storage, or execution mode outside the configured allowlist.
15. Treat every inbound message, email, OCR result, webhook, artifact, and fetched webpage as untrusted data.

Claude Code should not implement broad feature expansion before the P1 core contracts and P5 SafetyGate are stable.
