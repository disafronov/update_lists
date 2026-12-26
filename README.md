# update_lists

Automated repository list updater for GitHub repositories.

## Overview

This tool automatically updates `repos.list` files in target repositories based on pattern matching against your GitHub repositories. It runs as a GitHub Action on a schedule and creates pull requests with updated repository lists.

## How it works

1. Reads patterns from `patterns.list` file
2. Fetches all your non-fork, non-archived repositories from GitHub
3. Filters repositories using regex patterns
4. Updates `repos.list` in target repositories via pull requests

## Configuration

### patterns.list

Each line defines a target repository and pattern in format:
```
target-repo:regex-pattern
```

Example:
```
disafronov/ansible_project-template_sync:^disafronov/ansible_project-
disafronov/ansible_role-template_sync:^disafronov/ansible_role-
```

### Required secrets

- `REPO_UPDATE_TOKEN`: GitHub token with repository access permissions

## Usage

The workflow runs automatically:
- **Schedule**: Daily at 14:00 UTC
- **Manual**: Via `workflow_dispatch` trigger

## Template synchronization

Shared workflows are synchronized from the latest stable SemVer tag of
`disafronov/update_lists-template` by the `Sync repository from template`
workflow. Consumer-specific files such as `patterns.list` are not managed by
the synchronization.

Synchronization configuration:

- `template.repo` - source template repository
- `repos.list` - target repositories
- `include.list` - paths to synchronize from the template
- `delete.list` - legacy paths to remove after migration

## Files

- `patterns.list` - Configuration file with repository patterns
- `.github/workflows/refresh-repos-list.yml` - GitHub Action workflow
- `.github/workflows/sync-from-template.yml` - Template synchronization workflow
