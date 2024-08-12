Before using `git-sync`, you need to create a configuration file named `config.yaml`. The default path for the configuration file is `~/.config/git-sync/config.yaml`.

Here's an example configuration file:

```yaml
# Git Sync Configuration

# Repository settings
include_forks: false # Include forked repositories
include_repos: [] # Include specific repositories
exclude_repos: [] # Exclude specific repositories
include_orgs: [] # Include repositories from specific organizations
exclude_orgs: [] # Exclude repositories from specific organizations

# Authentication
token: <personal_access_token>
username: <username>

# Server settings
backup_dir: /path/to/backup
cron: * * * * * # run every 24 hours at 00:00
platform: github
server:
  domain: github.com
  protocol: https
```

| Field           | Description                                                                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `username`      | Your GitHub username.                                                                                                                                                                                                                                               |
| `token`         | Your GitHub personal access token. You can create a new token [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#about-personal-access-tokens). Ensure that the token has the `repo` scope. |
| `include_repos` | A list of repositories to include in the backup. If set then only these repositories will be backed up.                                                                                                                                                             |
| `exclude_repos` | A list of repositories to exclude from the backup. If set then all repositories except these will be backed up.                                                                                                                                                     |
| `include_orgs`  | A list of orgs to include in the backup. If set then repositories only from these organizations will be backed up                                                                                                                                                   |
| `exclude_orgs`  | A list of orgs to exclude from the backup. If set then all organization repositories except these orgs will be backed up.                                                                                                                                           |
| `backup_dir`    | The directory where the repositories will be backed up. Default is `~/git-backups`.                                                                                                                                                                                 |
| `include_forks` | If set to `true`, forks of the user's repositories will also be backed up. Default is `false`.                                                                                                                                                                      |
| `cron`          | The cron expression to run the sync job periodically.                                                                                                                                                                                                               |
| `platform`      | The platform to use for syncing repositories. Currently, it supports `github`, `gitlab` and `bitbucket`.                                                                                                                                                            |
| `server`        | The server settings. This includes the `domain` and the `protocol` which is `http` or `https`                                                                                                                                                                       |

> Note: The `include_repos`, `exclude_repos`, `include_orgs` and `exclude_orgs` fields accept repository/organization name as well as glob patterns. The patterns supported are those defined by [filepath.Match](https://pkg.go.dev/path/filepath#Match).

Here are [some examples](https://github.com/AkashRajpurohit/git-sync/wiki/Examples) you can see for different configurations

> Note: The `include_repos`, `exclude_repos`, `include_orgs` and `exclude_orgs` fields accept repository/organization name as well as glob patterns. The patterns supported are those defined by [filepath.Match](https://pkg.go.dev/path/filepath#Match).

Here are [some examples](https://github.com/AkashRajpurohit/git-sync/wiki/Examples) you can see for different configurations