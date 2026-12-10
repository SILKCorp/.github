# CLAUDE.md — SILKCorp/dot-github

_Last verified: 2026-12-06._

This repo is the GitHub-style organization profile for SILK Corp, PBC: one `profile/README.md` that lists the SILK projects and websites. It is the public face of the org, so nothing internal goes in it.
Owned by the reserve unit (Commander cmd-reserve); the repo names no owner, so this is the default.

## Build, test, run, ship

- Build: none. No build step, package manifest or Dockerfile exists.
- Test: none automated. There is no `.gitlab-ci.yml`, so no pipeline runs on the MR. Check edits by hand (`git diff`, render the Markdown).
- Run: nothing runs. The file is served as the org profile page.
- Ship: MR, then review and merge. No deploy path, no Argo CD application, no namespace.

## Layout and traps

- `profile/README.md` is the only file. Edits there render publicly: no internal hostnames, cluster details, client names or secrets.
- Keep the project and website lists in sync with the SILK Corp projects; links are public URLs.
- No AGENTS.md. Agent guidance lives here only.

## Decisions

- No ADRs exist in this repo (no `docs/adr`).

## Fleet standards

Fleet rules: `~/.claude/CLAUDE.md`. Ownership statement: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Do not copy either here.
