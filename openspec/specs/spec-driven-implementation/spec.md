# spec-driven-implementation Specification

## Purpose

Turn a ready issue into reviewed, traceable code through OpenSpec, without disturbing other work.

## Requirements

### Requirement: Work starts from an OpenSpec change
The Dev Bot SHALL write an OpenSpec change before editing any code.

#### Scenario: Issue ready to implement
- **WHEN** the owner marks an issue ready
- **THEN** the Bot creates the OpenSpec artifacts and stops for review before applying them

### Requirement: One worktree and one branch per task
The Bot SHALL use a new branch and a separate git worktree for each task, and SHALL NOT edit the clean local clone.

#### Scenario: Two tasks at once
- **WHEN** two tasks run in parallel
- **THEN** each has its own worktree and branch, and neither changes the other's files

### Requirement: Pull requests stay drafts
The Bot SHALL open PRs as drafts and SHALL NOT merge or enable auto-merge. It SHALL apply the label to the issue.

#### Scenario: Implementation finished
- **WHEN** the tasks are done and tests pass
- **THEN** a draft PR in English links the issue and the owner decides to merge

### Requirement: Worktrees are removed after use
The Bot SHALL remove a worktree it created once its work is pushed.

#### Scenario: Task done
- **WHEN** the branch is pushed
- **THEN** the worktree is removed
