# Development conventions

## Working practice
- Keep changes small, reviewable, and tied to a phase requirement.
- State intended files and acceptance criteria before implementation.
- Stay within the approved phase; do not quietly add writes, remote access, or execution.
- Keep UI, adapters, persistence, and local execution boundaries understandable and separate.
- Use typed interfaces and validate untrusted data at boundaries.
- Separate configuration from secrets; examples use placeholders only.

## Quality
- Use checks appropriate to the chosen stack: formatting, linting, type checks, and focused coverage of security-sensitive boundaries.
- Review accessible semantics, keyboard use, focus, contrast, scalable text, and reduced motion.
- Include loading, empty, stale, offline, permission, and error states.
- Review dependency changes. Never claim a check ran unless it did.

## Security and documentation
- Never commit credentials, local state, generated secrets, or personal data.
- Require human review for permission changes, provider writes, network exposure, execution policy, and retention changes.
- Update architecture/security docs when trust boundaries or data flows change.
- Date decision records and include context, options, decision, consequences, and status.

## Git and UI
- Use focused commits and review diffs for secrets and unrelated changes.
- Do not merge, publish, deploy, or change permissions without explicit direction.
- Follow the espresso-luxury direction: Fraunces headings, Manrope body, restrained champagne gold, readable translucent surfaces, and purposeful motion that honors reduced-motion settings.
