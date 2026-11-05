# Roadmap and phase plan

Phases are sequenced by risk and dependency. Do not skip security and acceptance gates.

## Phase 0 — Foundation
**Deliver:** confirm platform/stack constraints; document architecture, data classification, threat model, and provider permissions; establish design direction; confirm first repositories, Notion pages, and Phase 1 acceptance criteria.

**Exit:** the user has reviewed scope, architecture, assumptions, and acceptance criteria. No unresolved choice is treated as authorization for broad access.

## Phase 1 — Read-only dashboard
**Deliver:** responsive accessible shell; selected GitHub repositories and Notion pages; read-only repository/activity/issue/PR summaries; canonical links and freshness; loading, empty, permission, offline, and error states.

**Exit:** user can authenticate, select/remove projects, review summaries, open Notion, and disconnect. No provider writes, command execution, or homelab control.

## Phase 2 — Controlled Claude Code handoff
**Deliver:** local Windows companion; authenticated expiring task handoff; directory allowlist; scope preview; local approval each run; cancellation, timeout, output limits, redaction, and minimal audit.

**Exit:** out-of-policy requests are rejected; no run without local approval; user can cancel and inspect a summary; provider content cannot cause execution.

## Phase 3 — Secure access from anywhere
**Deliver:** private access pattern suited to user's devices/network; strong authentication and protected transport; short-lived sessions, revocation, access visibility, recovery procedure, and exposure review.

**Exit:** no unauthenticated public endpoint; revocation and recovery exercised; exposure and data-flow review recorded.

## Phase 4 — Windows 11 homelab monitoring
**Deliver:** explicit host registration; separate agent identity; allowlisted read-only metrics; visible source, sample time, freshness, and offline state; independent revocation.

**Exit:** agent is authenticated, scoped, observable, and revocable. No remote shell or configuration changes.

## Later opportunities
Consider provider writes, trends, additional integrations, or automation only after defining permission boundaries, user value, retention, and acceptance criteria.

## Cross-phase gates
Accessible semantics, keyboard support, focus, contrast, and reduced motion; no secrets in source, client bundles, logs, or docs; accurate stale/error states; focused checks on security boundaries; disconnect and data removal; current architecture/security docs.
