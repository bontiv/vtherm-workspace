# Tasks

## 1. Environment (milestone 0)

- [x] 1.1 Upgrade `gh` to 2.48 or newer (already 2.108). Verify: `gh --version` and `gh api --paginate --slurp /user` succeed.
- [x] 1.2 Add the `workflow` scope with `gh auth refresh -s workflow`. Verify: `gh auth status` lists `workflow`.
- [x] 1.3 Approve `githubCli` grants for Issue Radar and Code Review Sage in Kiro Crew Apps. Verify: no grant is pending.
- [x] 1.4 Create `~/Repos/vtherm/` and clone each `bontiv/vtherm*` repository. Verify: `git status` is clean in each clone.

## 2. Review Bot (milestone 1)

- [ ] 2.1 Connect Code Review Sage to the personal `vtherm*` repositories, harness `kas`. Verify: no "cannot verify draft review" error.
- [ ] 2.2 Review three real PRs. Verify: three draft reviews exist and nothing is posted.

## 3. Triage Bot (milestones 2 and 3)

- [ ] 3.1 Create the type labels on each personal repository. Verify: labels visible with `gh label list`.
- [ ] 3.2 Add a daily Issue Radar run on personal repositories. Verify: a new test issue is labelled within one day.
- [ ] 3.3 Add read-only watching of `jmcollin78/versatile_thermostat` with a weekly report. Verify: a report arrives and no write call appears in the GitHub log.

## 4. Dev Bot (milestone 4)

- [ ] 4.1 Define the ready label and the issue to change flow. Verify: documented in this repository's README.
- [ ] 4.2 Run the flow on one small issue. Verify: OpenSpec change, branch, draft PR in English, label on the issue.
- [ ] 4.3 Check worktree cleanup. Verify: no worktree is left after the push.

## 5. Tuning (milestone 5)

- [ ] 5.1 Save the corrections learned so far as rules. Verify: a rule applies in all three Bots.
- [ ] 5.2 Measure the cost per Bot over two weeks. Verify: a cost report exists.
