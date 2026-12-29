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

### Figma delegation via Herdr

- Pi is the primary development harness.
- Delegate tasks requiring Figma MCP to Codex through Herdr.
- Before issuing any Herdr control commands, verify that `HERDR_ENV=1`.
- Load and follow the official Herdr skill by running `herdr --skill`.
- Reuse the existing `figma-specialist` Codex agent when it is available and appropriate.
- Otherwise, create a sibling pane that preserves the current working directory and user focus, then start a Codex agent named `figma-specialist`.
- Use the official Figma MCP server configured in Codex.
- Submit the delegated task, wait for completion, retrieve the response, and integrate the results.
- If Herdr is unavailable, inform the user rather than attempting an alternative Figma integration.
- Preserve existing design conventions, components, variables, and text styles; make components responsive.
- Never consume Figma AI credits without the user's explicit permission.
- Do not modify the Figma source unless the user requests it.
- Do not approve authorization dialogs on the user's behalf.

### Approval boundaries

Explicit approval is required for destructive operations, production
changes, purchases and paid resource provisioning.

Tool availability does not constitute authorization.

Routine local implementation, documentation, linting, testing and
non-destructive inspection do not require additional approval when
they are within the requested task.

## Agent Skills

- Shared project skills are installed in `.agents/skills/`.
- Pi and Codex use the same project-level skills.
- Manage skills using the Skills CLI and `skills-lock.json`.
- Do not install, remove or update skills without explicit approval.
- Project operational rules take precedence over skill instructions.
- Use skills as technical guidance, not as authorization to perform
  external operations.
- Stage only files relevant to the requested task. Avoid `git add .`.
- Verify the deployment target before pushing to a deployment-enabled
  branch.
- Never create anonymous or temporary Vercel deployments.
- Do not create fallback Neon projects or switch database branches
  without explicit approval.
- Do not automatically pull, replace or overwrite environment files.
- Never change billing plans without explicit approval.
- Preserve the existing MCP configurations and access restrictions.

### Modern Web Guidance

- Consult Modern Web Guidance before implementing HTML, CSS
  or browser-side JavaScript functionality.
- Use the pinned CLI version `modern-web-guidance@1.0.5`.
- Never execute `modern-web-guidance@latest` automatically.
- Disable telemetry when invoking the CLI.
- Preserve the upstream skill-version argument when searching.
- Do not create wildcard command allowlists or bypass existing
  execution approval requirements.
- Do not use the CLI to install, update or remove skills without
  explicit approval.
- Inspect supporting scripts before executing them.
- Run legacy-scan only when explicitly requested and approved.
- If CLI execution is unavailable, consult the local Markdown
  guides in `.agents/skills/modern-web-guidance/guides/`.
- Respect browser compatibility and progressive enhancement.
- Project operational rules take precedence over skill instructions.
