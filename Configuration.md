Before using `git-sync`, you need to create a configuration file named `config.yaml`. The default path for the configuration file is `~/.config/git-sync/config.yaml`.

Here's an example configuration file:

```yaml
# Git Sync Configuration

# Repository settings
include_forks: false # Include forked repositories
include_wiki: true # Include wiki's
include_issues: false # Include issues backup (GitHub & GitLab only)
include_repos: [] # Include specific repositories
exclude_repos: [] # Exclude specific repositories
include_orgs: [] # Include repositories from specific organizations
exclude_orgs: [] # Exclude repositories from specific organizations
raw_git_urls: [] # Raw valid git URLs

# Authentication
username: <username>
tokens: [<token 1>]

# Server settings
backup_dir: /path/to/backup
clone_type: bare # Clone type: bare, shallow, mirror or full. Default: bare
cron: 0 0 * * * # run every 24 hours at 00:00
concurrency: 5
retry:
  count: 3
  delay: 10 # in seconds
platform: github
server:
  domain: github.com
  protocol: https
notification:
  enabled: true
  only_failures: false
  ntfy:
    topic: 'backup'
    server: 'https://ntfy.sh' # Optional
    username: 'akash' # Optional
    password: 'password' # Optional
    priority: 4 # Optional (1-5)
    tags: ['backup'] # Optional
  gotify:
    url: 'http://localhost:2444'
    app_token: 'your_app_token'
    priority: 4 # Optional (1-5)
telemetry:
  enabled: true # Set to false to opt out of anonymous telemetry
rewrite_protection:
  enabled: true # Keep history that upstream force-pushed or deleted
  retention_days: 0 # 0 keeps it forever
```

| Field           | Description                                                                                                                                                                                                                                                         | Required                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `username`      | Your service username.                                                                                                                                                                                                                                               | Yes                                                             |
| `email`         | The email of your Atlassian account. Only used when the platform is `bitbucket`, where it replaces `username`. See [Generating Credentials](https://github.com/AkashRajpurohit/git-sync/wiki/Generating-Credentials#bitbucket). Added after v0.21.0.                                                           | Yes (only if the platform is `bitbucket`)                       |
| `tokens`         | List of service personal access token. You can create a new token [here](https://github.com/AkashRajpurohit/git-sync/wiki/Generating-Credentials). Ensure that the token has the `repo` scope. | Yes                                                             |
| `backup_dir`    | The directory where the repositories will be backed up.                                                                                                                                                                                                             | Yes  (For initial config, the suggested path is set to `~/git-backups`)                                |
| `platform`      | The platform to use for syncing repositories. Currently, it supports `github`, `gitlab`, `bitbucket`, `gitea` or `forgejo`.                                                                                                                                                            | Yes (But you can skip this when passing `raw_git_urls`)                                        |
| `include_wiki` | Include wiki in your backup process along with the code. Not available on Bitbucket, which removed wikis.                                                                                                                                                             | No (Default is `true`)                                         |
| `include_forks` | If set to `true`, forks of the user's repositories will also be backed up. Default is `false`.                                                                                                                                                                      | No (Default is `false`)    |
| `include_issues` | If set to `true`, issues will be backed up as JSON and Markdown files. Currently supported for GitHub and GitLab.                                                                                                                                                  | No (Default is `false`)    
| `include_repos` | A list of repositories to include in the backup. If set then only these repositories will be backed up.                                                                                                                                                             | No (Default is `[]`)                                            |
| `exclude_repos` | A list of repositories to exclude from the backup. If set then all repositories except these will be backed up.                                                                                                                                                     | No (Default is `[]`)                                            |
| `include_orgs`  | A list of orgs to include in the backup. If set then repositories only from these organizations will be backed up                                                                                                                                                   | No (Default is `[]`)                                            |
| `exclude_orgs`  | A list of orgs to exclude from the backup. If set then all organization repositories except these orgs will be backed up.                                                                                                                                           | No (Default is `[]`)                                            |                                       |
| `raw_git_urls`     | A list of raw git URLs to sync                                                                                                                                                                                                                                                 | No (Default is `[]`)                      |
| `cron`          | The cron expression to run the sync job periodically.                                                                                                                                                                                                               | No (Default is `""`)                                            |
| `concurrency`          | Number of repos being synced concurrently.                                                                                                                                                                                                             | No<sup>*</sup> (Default is `"5"`)                                            |
| `clone_type`          | The type of clone you want to perform. Options are: `bare`, `shallow`, `mirror` or `full`                                                                                                                                                                                                            | No<sup>*</sup> (Default is `bare`)                                            |
| `retry`        | The retry config. Allows user's to set a retry count and delay to auto-retry the failures during sync operations.                                                                                                                                                                       | No |
| `server`        | The server settings. This includes the `domain` and the `protocol` which is `http` or `https`. This is helpful if you are self hosting your git server.                                                                                                                                                                       | No |
| `workspace`     | The workspace name.                                                                                                                                                                                                                                                 | Yes (only if the platform is `bitbucket`)                       |
| `notification`     | Notification config, more details can be seen from the above sample configuration                                                                                                                                                                                                                                               | No                      |
| `telemetry`     | Telemetry config. Set `enabled: false` to opt out. See [Telemetry](https://github.com/AkashRajpurohit/git-sync/wiki/Telemetry) for details.                                                                                                                                                                                                                                               | No (Default is `enabled: true`)                      |

| `rewrite_protection`     | Keeps the commits that an upstream force-push, or a deleted branch or tag, would otherwise erase from the backup. `retention_days` deletes what was kept after that many days, `0` keeps it forever. See [the FAQ](https://github.com/AkashRajpurohit/git-sync/wiki/FAQs#what-happens-when-a-branch-is-force-pushed-or-deleted-upstream). Added after v0.21.0.                                                                                                                                                                                                                                               | No (Default is `enabled: true`, `retention_days: 0`)                      |

> '*' means that currently it is not required while we are before v1 release to maintain backward compatibility, but that can change after v1 release.

Note: The `include_repos`, `exclude_repos`, `include_orgs` and `exclude_orgs` fields accept repository/organization name as well as glob patterns. The patterns supported are those defined by [filepath.Match](https://pkg.go.dev/path/filepath#Match).

Here are [some examples](https://github.com/AkashRajpurohit/git-sync/wiki/Examples) you can see for different configurations