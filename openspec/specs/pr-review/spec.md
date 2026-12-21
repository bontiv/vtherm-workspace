# pr-review Specification

## Purpose

Give the owner a first review of each pull request on personal repositories, so the owner only decides and posts.

## Requirements

### Requirement: Every PR gets a draft review
The Review Bot SHALL produce a draft review for each open PR on `bontiv/vtherm*` repositories.

#### Scenario: PR opened
- **WHEN** a PR is opened or updated on a personal repository
- **THEN** a draft review with a verdict and comments is ready for the owner

### Requirement: Reviews are never posted by the Bot
The Bot SHALL NOT submit, approve or request changes on a PR.

#### Scenario: Draft ready
- **WHEN** the review is complete
- **THEN** it stays a draft until the owner posts it

### Requirement: Review output is in English
The Bot SHALL write review comments in English.

#### Scenario: Owner writes in French
- **WHEN** the owner asks in French
- **THEN** the posted-ready comments are still in English
