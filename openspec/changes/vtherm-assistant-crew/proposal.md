# Proposal

## Why

Versatile Thermostat (VTherm) work is spread over the base repository `jmcollin78/versatile_thermostat` and many `bontiv/vtherm*` repositories. Triaging issues, reviewing PRs and implementing changes by hand does not scale. A Kiro Crew with a few focused Bots can take the routine work while the owner keeps every decision that is visible to others.

## What Changes

- Add one Kiro Crew with three Bots: Triage, Review and Dev.
- Triage reads new issues on the personal `vtherm*` repositories and on the base repository, labels the personal ones, drafts replies and flags duplicates.
- Review reads PRs on the personal `vtherm*` repositories and writes draft review comments.
- Dev turns a ready issue into an OpenSpec change, a branch and a draft PR, working in one git worktree per task.
- Set shared rules: GitHub text in English, PRs stay drafts, no merge, the base repository is read-only.
- Prepare the environment: recent `gh`, `workflow` token scope, approved `githubCli` grants, clean local clones.

## Capabilities

### New Capabilities
- `issue-triage`: classification, labels, draft replies and duplicate detection for issues.
- `pr-review`: draft-only review of pull requests on personal repositories.
- `spec-driven-implementation`: issue to OpenSpec change to branch to draft PR, in isolated worktrees.
- `repo-access-policy`: which repositories each Bot may read or write, and what it may never do.

### Modified Capabilities

## Impact

- No code of any `vtherm*` project changes.
- Needs `gh` 2.48 or newer, a token with the `workflow` scope, and approved `githubCli` grants for the Kiro Crew apps.
- Uses the Kiro Crew apps Issue Radar and Code Review Sage, and the OpenSpec skills.
- Out of scope: EpicGames repositories, merging, publishing releases, writing on `jmcollin78/*` repositories.
