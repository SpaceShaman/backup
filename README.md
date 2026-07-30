# GitHub Backup

Mirrors GitHub repositories to GitLab with [Gickup](https://github.com/cooperspencer/gickup) and GitLab CI.

The current configuration backs up repositories, wikis, and gists. Pipelines can be started manually or from a GitLab schedule.

## Setup

1. Update the GitHub and GitLab usernames in [`conf.yml`](conf.yml).
2. Generate the access tokens described below.
3. Add both tokens to the GitLab project as CI/CD variables.
4. Run the pipeline from **Build → Pipelines**, or create a schedule under **Build → Pipeline schedules**.

The job runs only for manual and scheduled pipelines.

### GitHub token

Open **Settings → Developer settings → Personal access tokens → Fine-grained tokens** and select **Generate new token**.

Use the following settings:

- **Resource owner:** the account whose repositories will be backed up.
- **Repository access:** all repositories, or select the repositories you need.
- **Repository permissions → Contents:** Read-only.
- **Account permissions → Gists:** Read-only, while `gists: true` is enabled.

Set an expiration date, generate the token, and copy it immediately. Access to organization repositories may require approval from an organization owner.

### GitLab token

Open **Edit profile → Access → Personal access tokens**, create a personal access token, and enable the `api` scope. Set an expiration date and copy the generated token immediately.

### CI/CD variables

In the GitLab project, open **Settings → CI/CD → Variables** and add:

| Key | Value |
| --- | --- |
| `GITHUB_TOKEN` | GitHub token |
| `GITLAB_TOKEN` | GitLab token |

For both variables, use type **Variable**, environment scope **All**, and visibility **Masked and hidden**. Enable **Protect variable** only when the backup pipeline always runs on a protected branch or tag.

Never commit token values to the repository.

## Configuration

Backup sources and destination settings live in [`conf.yml`](conf.yml). The CI job and pinned Gickup image are defined in [`.gitlab-ci.yml`](.gitlab-ci.yml).

`force: true` and `mirror.enabled: true` make GitLab an exact mirror of GitHub. Branches or tags removed from GitHub may also disappear from GitLab, so the destination projects should be treated as read-only backups.

This setup mirrors Git data; it does not back up repository settings, secrets, Actions history, project boards, or all issue and pull request metadata.
