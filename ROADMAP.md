# Roadmap

This roadmap starts after the recorded OpenAI demo has been reviewed. The demo
cut stays conservative: failed Pipeline Hooks produce report output, and
controlled mutations require an explicit human action.

## Post-Review Priorities

### 1. GitLab Mention-To-Fix Flow

Allow a user to reply to a Codex Pipeline Triage MR note and mention the Codex
service account to request a fix.

Expected shape:

- Keep webhook-triggered triage report-only for controlled mutations.
- Treat the GitLab note reply as a separate, explicit human request.
- Require the reply to mention the configured Codex service account.
- Validate the project, MR, actor, policy, and existing schema-valid triage run.
- Run the same deterministic fix-MR executor path used by the run-detail
  `Create bot fix MR` button.
- Post the action result back to the original MR thread.

Safety constraints:

- Do not action solely because Codex reports high confidence.
- Do not let raw GitLab note text become an instruction stream.
- Do not auto-merge.
- Do not commit to the user's branch.
- Keep every GitLab mutation behind schema validation, policy checks, and
  deterministic executor code.

### 2. Restart-Safe Project Token Storage

Replace the current local-demo in-memory project-token boundary with durable
server-side storage.

Options to evaluate:

- encrypted SQLite field.
- OS keychain-backed secret reference.
- external secret-store reference.

Acceptance criteria:

- Connected project metadata and project-token material remain usable after app
  restart.
- Raw tokens are never rendered, logged, passed as command-line arguments, or
  committed.
- Token rotation and reconnect behavior are documented.

### 3. Reporting Module Decomposition

Split the current reporting orchestration into smaller modules before adding
more action types.

Candidate modules:

- triage result selection and fallback handling.
- report/note rendering.
- action planning and policy decisions.
- MR and issue reporting.
- retry execution.
- fix-MR execution.
- follow-up monitor reporting.

Goal: keep the public workflow entrypoint easy to read while reducing the risk
of unrelated changes in the reporting path.

### 4. Storage-Level Idempotency

Move webhook/action idempotency from read-before-insert checks to SQLite-backed
constraints and transactional create-or-get behavior.

Initial targets:

- one triage run per connected project and pipeline ID.
- one action log per action idempotency key.
- duplicate webhook delivery remains `204` and cannot create duplicate GitLab
  side effects under concurrent delivery.
