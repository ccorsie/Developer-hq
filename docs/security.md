# Security model

## Goals
Protect provider access, minimize retained project data, keep source code and local command authority outside the web service, prevent untrusted content from authorizing execution, and make remote access revocable. Later monitoring remains read-only and separate.

## Assets and threats
Assets include provider tokens/sessions, project metadata, source code/local directories, Claude Code capability, homelab identity/health data, logs, and audit records. Threats include stolen sessions or excess OAuth scopes; prompt injection in issues, PRs, docs, or code; forged/replayed task requests; path traversal or arbitrary execution; public exposure; leakage through logs/cache/browser storage; and stale or forged metrics.

## Required controls
### Identity and providers
- Choose strong, MFA-capable authentication for remote use.
- Use least privilege; GitHub is read-only in Phase 1.
- Store credentials in an appropriate secret store or OS-backed facility, encrypted at rest.
- Keep secrets out of browsers and commits; support disconnect and revocation.

### Untrusted content and authorization
- Treat all provider and repository content as data, never policy or permission.
- A webhook, issue, PR, Notion edit, or repository file cannot trigger execution.
- Require local approval for every Claude Code run.
- Bind requests to user, task, allowlisted path, scope, expiry, and replay protection.
- Validate input and output at integration boundaries.

### Local execution and remote access
- Keep execution in a separate local companion, not a web handler.
- Allow explicit directories; reject traversal and symlink escapes.
- Limit time/output, support cancellation, redact sensitive values, and constrain tools/network.
- Do not expose local agent/admin ports directly to the public internet.
- Select and document a private access method, protected transport, revocation, and recovery.
- Monitoring agents have separate identities and read-only metric access; no shell or configuration changes.

### Data and operations
- Define retention, deletion, encryption, backup, and recovery before storing live data.
- Keep logs structured, redacted, access-controlled, and bounded.
- Do not log secrets, full prompts by default, or unlimited terminal output.
- Show source and timestamp; stale data must not appear current.

## Review gates
Before provider connection, review scopes, storage, browser exposure, disconnect behavior. Before task handoff, review local enforcement, paths, replay protection, approval UX, limits, cancellation, and redaction. Before remote access, review identity, network exposure, transport, revocation, recovery, and minimization. Before monitoring, review agent identity, metric allowlist, updates, retention, and revocation.

Document token/session revocation, companion shutdown, monitoring revocation, backup restoration, and incident response before remote use. Do not claim guarantees without evidence.
