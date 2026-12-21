# Design

## Context

The `vtherm-workspace` repository pins each VTherm project as a git submodule. Kiro Crew already offers Issue Radar (issues), Code Review Sage (PR reviews) and OpenSpec skills. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- One Crew with three focused Bots, reusing existing apps.
- All visible actions on GitHub stay with the owner, except labels and draft PRs on personal repositories.

**Non-Goals:**
- A second Crew, a new app, or any change to a `vtherm*` project's code.
- Merging, releasing, or writing on repositories owned by others.

## Decisions

- **One Crew, three Bots.** Memory and GitHub grants are shared, and setup is simpler. Alternative: one Crew per task, rejected for duplicated setup. A second Crew becomes useful only to isolate accounts or machines.
- **Triage and Review use `gh`, with no clone.** Less disk, nothing to keep in sync.
- **Dev uses one worktree per task**, created from a clean clone under `~/Repos/vtherm/<repo>/`, in `$KIROCREW_SCRATCH`. This avoids two Bots editing the same files.
- **Drafts only.** Replies, reviews and PRs stay drafts. Alternative: auto-post, rejected for risk of wrong public text.
- **English for GitHub text**, whatever language the owner uses.

## Risks / Trade-offs

- `gh` older than 2.48 rejects `--slurp` → upgrade `gh` in milestone 0.
- The "Kiro CLI" harness loses the reviewer session (kirodotdev/KiroCrew#54741) → stay on `kas` and skip reviewer follow-up questions.
- `githubCli` grants pending → approve them in Apps.
- Token cost of daily runs → script-only crons where possible, review cost at milestone 5.
