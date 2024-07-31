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

### Log level

You can specify the log level using the `--log-level` flag. For example:

```bash
git-sync --log-level=debug
```

Default log level is `info`.
