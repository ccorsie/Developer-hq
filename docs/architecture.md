# Architecture

**Status:** Proposed. This sets boundaries but does not select an irreversible stack or hosting provider. Confirm the user's environment and constraints first.

## Components
- **Web client:** dashboard, project selection, connection/freshness indicators, and approval surfaces.
- **Application API:** authenticated sessions, project configuration, normalized read models, provider orchestration, and bounded audit events.
- **Provider adapters:** GitHub and Notion interfaces that preserve canonical links, provenance, and freshness.
- **Persistence/cache:** user configuration and minimum necessary metadata. Define encryption, retention, deletion, and backup before live data storage.
- **Local companion (Phase 2):** Windows process that receives expiring task proposals over an authenticated outbound channel, enforces local policy, and requires local approval before invoking Claude Code.
- **Monitoring agent (Phase 4):** separate and revocable read-only reporting component for registered hosts.
- **Operations:** health signals and structured, redacted logs. Avoid secrets and unbounded command output.

## Trust boundaries
1. Browser to application API.
2. Application API to GitHub and Notion.
3. Application service to local companion.
4. Local companion to filesystem, tools, and Claude Code CLI.
5. Monitoring agent to application service.
6. Remote device to hosted or private access layer.

Validate and authorize at each boundary. Provider and repository content is untrusted input.

## Data flows

### Phase 1
The user authenticates and selects repositories and Notion pages. The API requests permitted metadata through provider adapters. The dashboard shows source links and whether data is live, cached, stale, disconnected, or unavailable. Full work remains in GitHub and Notion.

### Phase 2
The user proposes a bounded task and selects an allowlisted local directory. The service sends an authenticated, expiring, replay-resistant proposal. The companion checks identity, age, path, and policy, then presents the task and scope for local approval. Only then may it invoke Claude Code. The user can cancel; time and output are bounded. Provider content cannot authorize a run.

### Phase 4
A separately authenticated agent reports only approved read-only metrics from an explicitly registered host. The dashboard shows host identity, sample time, and freshness. Monitoring adds no remote shell or configuration changes.

## Constraints
- Keep provider adapters replaceable and isolated from UI.
- Keep local execution out of web request handlers.
- Do not expose an unauthenticated management port.
- Prefer an outbound local-companion connection where feasible; transport remains undecided.
- Make rate limits, partial outages, and stale data explicit.
- Define minimization and retention before choosing persistence.

## Decisions to resolve
Hosting shape; frontend/API stack; identity and sessions; private remote access; companion transport and updates; storage, encryption, backup, retention and deletion; observability and recovery.
