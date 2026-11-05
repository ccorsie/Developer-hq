# Developer HQ

A private personal command centre for software projects: GitHub activity, Notion project context, a user-controlled Claude Code workflow, and later read-only Windows 11 homelab health monitoring.

## Product direction
An Apple-quality, espresso-luxury workspace: calm and editorial, with translucent panels, restrained champagne-gold details, Fraunces headings, and Manrope body typography. Accessibility and readable states take priority over decoration.

## Roles and sources of truth
- **Claude Code is the implementer.** It changes code in bounded, user-approved tasks.
- **ChatGPT is the user's advisor.** It helps with product decisions, architecture, trade-offs, and planning.
- **The user owns decisions and approvals.**
- **GitHub is canonical for code, issues, and pull requests.**
- **Notion is canonical for plans, decisions, and project documentation.**

Developer HQ is separate from the Cyber Command Centre. Do not merge their scope unless the user explicitly asks.

## Goals
- See selected GitHub repositories, activity, issues, and pull requests in one dashboard.
- Link each project to its Notion plan and decisions.
- Add controlled local Claude Code handoff in a later phase.
- Design secure anywhere access without exposing local administration surfaces.
- Add Windows 11 homelab monitoring later, read-only at first.

## Roadmap
1. Foundation: confirm platform, architecture, security assumptions, and acceptance criteria.
2. Read-only dashboard: GitHub data, Notion links, freshness and error states.
3. Controlled Claude Code handoff: local companion, directory allowlist, approval per run, cancellation and bounded output.
4. Secure anywhere access: strong authentication, private access design, revocation and exposure review.
5. Homelab monitoring: separately authenticated hosts and allowlisted read-only metrics.

## Documentation
- [Architecture](docs/architecture.md)
- [Roadmap](docs/roadmap.md)
- [Security model](docs/security.md)
- [Integration requirements](docs/integrations.md)
- [Development conventions](docs/development.md)
- [Claude Code instructions](CLAUDE.md)
- [Decision records](docs/decisions/)

## Current status
This repository starts with product planning and requirements. The stack, hosting model, remote-access method, and first connected projects remain open decisions. Phase 1 is read-only. No secrets, deployments, public endpoints, or broad permissions are part of this initial scope.

Read this README and the linked documents before implementation. Keep work within the phase approved by the user and record material decisions in docs/decisions/.
