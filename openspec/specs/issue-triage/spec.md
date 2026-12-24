# issue-triage Specification

## Purpose

Classify new issues on VTherm repositories so the owner reads a short, labelled queue instead of raw issues.

## Requirements

### Requirement: New issues are triaged within one day
The Triage Bot SHALL review every new issue of the watched repositories at least once per day.

#### Scenario: New issue on a personal repository
- **WHEN** a new issue appears on a `bontiv/vtherm*` repository
- **THEN** the Bot applies a type label and a summary comment is prepared for the owner

### Requirement: Labels are written only on personal repositories
The Bot SHALL write labels only on `bontiv/*` repositories.

#### Scenario: New issue on the base repository
- **WHEN** a new issue appears on `jmcollin78/versatile_thermostat`
- **THEN** the Bot writes nothing on GitHub and adds a draft reply to a weekly report

### Requirement: Duplicates are flagged
The Bot SHALL name an existing issue when it judges a new issue to be a duplicate.

#### Scenario: Likely duplicate
- **WHEN** a new issue matches an open or closed issue
- **THEN** the report links both issues and gives the reason

### Requirement: Replies are drafts in English
The Bot SHALL write every draft reply in English and SHALL NOT post it.

#### Scenario: Reply drafted
- **WHEN** the Bot proposes a reply
- **THEN** the reply is in English and waits for the owner to post it
