# GitHub Backup to GitLab

A simple GitLab CI pipeline that regularly backs up all repositories from a GitHub account to GitLab using [Gickup](https://github.com/cooperspencer/gickup).

The backup includes:

- public and private repositories,
- branches and tags,
- full Git history,
- GitHub Wikis,
- GitHub Gists,
- repositories from selected GitHub organizations.

Repositories are mirrored to GitLab and can be updated automatically using scheduled pipelines.

## Requirements

- a GitHub account,
- a GitLab account,
- a GitHub Personal Access Token,
- a GitLab Personal Access Token.

## Repository structure

```text
.
├── .gitlab-ci.yml
└── conf.yml
```

## Configuration

Create a `conf.yml` file:

```yaml
source:
  github:
    - token: GITHUB_TOKEN
      user: YOUR_GITHUB_USERNAME

      wiki: true
      gists: true
      starred: false
      contributed: false

      exclude:
        - github-backup

      includeorgs:
        - YOUR_GITHUB_ORGANIZATION

destination:
  gitlab:
    - token: GITLAB_TOKEN
      url: https://gitlab.com
      user: YOUR_GITLAB_USERNAME

      visibility:
        repositories: private

      force: true

      mirror:
        enabled: true
```

Remove `includeorgs` if you do not want to back up repositories from a GitHub organization.

## GitLab CI pipeline

Create a `.gitlab-ci.yml` file:

```yaml
stages:
  - backup

github-backup:
  stage: backup

  image:
    name: ghcr.io/cooperspencer/gickup:0.10.45@sha256:b4a84f04163099d9f41c648e78a8402d8e6dfe1ece07ccdb3d439543aec5f378
    entrypoint: [""]

  script:
    - |
      test -n "$GITHUB_TOKEN" || {
        echo "Missing GITHUB_TOKEN"
        exit 1
      }

      test -n "$GITLAB_TOKEN" || {
        echo "Missing GITLAB_TOKEN"
        exit 1
      }

      /gickup/gickup "$CI_PROJECT_DIR/conf.yml"

  rules:
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
    - if: '$CI_PIPELINE_SOURCE == "web"'
    - if: '$CI_PIPELINE_SOURCE == "push"'
```

The Docker image is pinned to a specific version and digest to reduce supply-chain risk.

## GitHub token

Create a fine-grained GitHub Personal Access Token.

Use the following settings:

```text
Repository access: All repositories

Repository permissions:
- Contents: Read-only
- Metadata: Read-only
```

No account permissions are required.

## GitLab token

Create a GitLab Personal Access Token with the following scope:

```text
api
```

Gickup needs this permission to create and update GitLab projects.

## GitLab CI/CD variables

Open:

```text
Settings → CI/CD → Variables
```

Add the following variables:

```text
GITHUB_TOKEN
GITLAB_TOKEN
```

Recommended settings:

```text
Visibility: Masked and hidden
Protect variable: disabled
Environment scope: All
```

Never commit the actual token values to the repository.

## Running the backup

Run the pipeline manually from:

```text
Build → Pipelines → New pipeline
```

To run it automatically, create a scheduled pipeline under:

```text
Build → Pipeline schedules
```

Example schedule for a daily backup at 03:00:

```cron
0 3 * * *
```

## Existing repositories

When a destination repository already exists, Gickup updates its Git mirror.

Unchanged Git objects are not transferred again.

With the following configuration:

```yaml
force: true

mirror:
  enabled: true
```

the GitLab repository is treated as a mirror of GitHub.

Branches or tags that exist only on GitLab may be overwritten or removed. Destination repositories should therefore normally be treated as read-only backups.

## Organization repositories

Public organization repositories can be included with:

```yaml
includeorgs:
  - ORGANIZATION_NAME
```

A separate GitHub token may be required for private organization repositories when the existing token belongs only to a personal account.

## Security notes

- Use a read-only GitHub token.
- Use a dedicated GitLab token.
- Set expiration dates for both tokens.
- Never commit tokens to the repository.
- Pin the Gickup container image to a version and digest.
- Periodically review pipeline logs and token access.
- Keep destination repositories private when they contain private source code.

The repository containing this configuration can be public as long as it does not contain any secrets.

## Limitations

This setup mirrors Git repositories. It does not provide a complete backup of every GitHub feature or setting.

It may not preserve:

- GitHub Actions secrets,
- repository settings,
- branch protection rules,
- Actions workflow history,
- project boards,
- all issue and pull request metadata.

