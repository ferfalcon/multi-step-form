# Issue tracker: GitHub

Use GitHub Issues in `ferfalcon/multi-step-form` for specs and tickets.
Use `gh` and pass `--repo ferfalcon/multi-step-form` to issue commands
so writes target this repository.

**PRs as a request surface: no.**

## Label

`ready-for-agent` is the only label configured for these skills.
Apply it when `/to-spec` publishes a spec or `/to-tickets` publishes
an approved ticket, unless instructed otherwise. A labeled ticket is
startable only when all its blockers are closed.

## Operations

- Fetch a ticket with `gh issue view <number> --repo ferfalcon/multi-step-form`.
- Publish a spec or ticket with `gh issue create --repo ferfalcon/multi-step-form`
  and supply its title, body, and `--label ready-for-agent`.
- Publish dependent tickets in dependency order. Use GitHub's native
  sub-issues and dependencies where available. If the installed `gh`
  lacks the flags, use `gh api` with the GitHub issue database IDs
  for the `sub_issues` and `dependencies/blocked_by` endpoints.
- If native relationships are unavailable, put `Part of #<parent>` or
  `Blocked by: #<number>` at the top of the ticket body, as applicable.
