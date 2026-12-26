## Commands

### Sync Repositories

To sync your repositories, run the following command:

```bash
git-sync
```

This command will clone or update all your repositories to the specified backup directory.

### Version

To check the version of `git-sync`, run the following command:

```bash
git-sync version
```

### Help

To view the help message, run the following command:

```bash
git-sync help
```

### Exit status

In releases newer than v0.21.0, `git-sync` exits with status `0` when every repository, wiki and issue backup succeeded and with status `1` when anything failed, when the list of repositories could not be read or when the configuration is invalid. This lets cron, systemd and CI notice a failed backup. Older releases always exit with `0`.

When running with `--cron`, `git-sync` keeps running after a failed sync and reports the failure in its logs and notifications. A scheduled run is skipped while the previous one is still in progress.

## Flags

### Configuration File

You can specify the path to the configuration file using the `--config` flag. For example:

```bash
git-sync --config /path/to/config.yaml
```

### Backup Directory

You can specify the backup directory using the `--backup-dir` flag. For example:

```bash
git-sync --backup-dir /path/to/backup
```

### Setup Cron

Since [v0.7.0](https://github.com/AkashRajpurohit/git-sync/releases/tag/v0.7.0), you can now setup cron job directly from the CLI tool instead of maintaining a cron job yourself. To do so, use the `--cron` flag and pass a [valid cron expression](https://pkg.go.dev/github.com/robfig/cron#hdr-CRON_Expression_Format).

```bash
git-sync --cron "* * * * *"
```

### Log level

You can specify the log level using the `--log-level` flag. For example:

```bash
git-sync --log-level=debug
```

Default log level is `info`. Available log levels are `debug`, `info`, `warn`, `error` and `fatal`.
