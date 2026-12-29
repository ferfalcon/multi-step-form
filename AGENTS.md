<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## MCP operational rules

### General

- Prefer existing tools and integrations over installing new ones.
- Use Context7 to verify current library and framework documentation
  when necessary.
- Never expose credentials, tokens or environment variable values.
- Preserve unrelated user changes.
- Restrict operations to this project unless explicitly authorized.

### GitHub

- Use the repository associated with this project.
- Reading repository information is permitted.
- Local development and testing may proceed within the requested task.
- Obtain explicit approval before pushing commits, merging pull
  requests, deleting branches or modifying repository settings.
- Never force-push without explicit approval.

### Vercel

- Restrict operations to the multi-step-form project.
- Reading project configuration, deployment status and logs is permitted.
- Obtain explicit approval before creating deployments, promoting
  deployments, performing rollbacks or modifying infrastructure.
- Obtain explicit approval before changing environment variables,
  domains, DNS records or security settings.
- Never purchase domains, credits or provision paid resources
  without explicit approval.

### Neon

- Project: multi-step-form.
- Project ID: late-pine-58247998.
- Maintain the existing read-only, project-scoped MCP configuration.
- Database inspection and read-only queries are permitted.
- Never bypass the read-only restriction.
- Obtain explicit approval before database writes, migrations,
  schema changes or infrastructure modifications.

### Figma

- Design source:
  https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/
- Treat the Figma source as the design reference.
- Implement responsive components.
- NEVER consume Figma AI credits without explicit user approval.

### Approval boundaries

Explicit approval is required for destructive operations, production
changes, purchases and paid resource provisioning.

Tool availability does not constitute authorization.

Routine local implementation, documentation, linting, testing and
non-destructive inspection do not require additional approval when
they are within the requested task.
