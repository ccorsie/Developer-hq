# Integration requirements

## GitHub
**Phase 1:** read-only, limited to user-selected repositories. Show repository metadata, recent activity where supported, issues, pull requests, canonical links, and freshness. Handle pagination, rate limits, private access, revoked permissions, and partial results. Avoid unnecessary long-lived copies of repository text. No writes in Phase 1.

## Notion
**Phase 1:** read-only access to explicitly selected project pages. Show title, canonical link, optional minimal preview, and project mapping. Notion remains the source of truth for plans and decisions. Do not change sharing or create public links. Provide a recovery path for missing/inaccessible mappings; minimize cached text.

## Claude Code CLI
**Phase 2:** local implementation tasks, not a hosted general-purpose shell. Use a Windows companion, allowlisted directories, explicit task scope, local approval on every run, expiring authenticated/replay-resistant handoff, cancellation, bounded time/output, redaction, and minimal audit. No execution from provider events or text. Claude Code implements; ChatGPT advises.

## Windows 11 homelab
**Phase 4:** explicitly registered hosts and read-only, allowlisted metrics. Separate credentials and revocation; show host and last-seen time. No public management endpoint, remote shell, or control action.

## Anywhere access
**Phase 3:** choose only after confirming devices and network constraints. Require strong authentication, protected transport, private access, short-lived sessions, and revocation. Prefer outbound companion connections where feasible. Do not forward an unauthenticated management port.

## Configuration
Keep secrets out of code, examples, and client bundles. Use placeholders only. Document scopes, credential storage, retention, disconnect, and failure behavior before implementation. Fail closed if execution identity or policy cannot be validated.
