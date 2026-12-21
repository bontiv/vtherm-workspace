# repo-access-policy Specification

## Purpose

State exactly where each Bot may read and write, so no Bot changes a repository it does not own.

## Requirements

### Requirement: Base repository is read-only
No Bot SHALL write to `jmcollin78/versatile_thermostat`, or to any repository not owned by `bontiv`.

#### Scenario: Reply wanted on the base repository
- **WHEN** a Bot has a reply for an issue or PR there
- **THEN** it gives the owner a draft and does not post

### Requirement: Excluded repositories are ignored
The Bots SHALL ignore `EpicGames` repositories.

#### Scenario: Repository listing
- **WHEN** a Bot lists repositories to watch
- **THEN** only `bontiv/vtherm*` and the base repository are included

### Requirement: Shared memory, separate code folders
The Bots SHALL share one memory, and Dev SHALL keep its code in its own worktrees.

#### Scenario: Rule learned
- **WHEN** the owner corrects one Bot
- **THEN** the rule applies to the other Bots
