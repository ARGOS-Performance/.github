# ARGOS Performance GitHub defaults

This public repository contains organization-wide GitHub contribution defaults for the private
ARGOS repositories. It intentionally contains no product documentation, roadmap information,
source code, issue content, credentials, or other private project data.

## Issue intake

The forms under [`.github/ISSUE_TEMPLATE`](.github/ISSUE_TEMPLATE) are inherited by organization
repositories that do not define a local issue-template directory. Each form:

- creates the issue in the repository where the form was opened;
- assigns the appropriate organization-level issue type; and
- adds the issue to the private **ARGOS Delivery** Project.

The Project assigns new issues to `Inbox`. Horizon, priority, effort, dates, ownership, and issue
relationships are triage decisions and are deliberately not guessed by these forms.

## Maintenance boundary

This repository is the single source for the shared forms. Do not copy them into individual
repositories. Adding any local `.github/ISSUE_TEMPLATE` content to a repository overrides the
organization defaults for that repository and must be treated as an explicit exception.

Do not include private ARGOS information in this public repository.
