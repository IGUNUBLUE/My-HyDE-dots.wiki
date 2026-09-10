# Backup

Nothing in this overlay writes over a file without keeping a copy first.

## Where backups live

```
~/.local/state/my-hyde-dots/backups/
```

Each run gets its own directory containing every file and symlink-rich managed tree that replaced an existing one.

## Restoring

Restore the most recent snapshot:

```bash
./restore.sh
```

Restore a specific older snapshot by passing its directory:

```bash
./restore.sh ~/.local/state/my-hyde-dots/backups/<snapshot>
```

Component-scoped restores exist for the pieces that install outside the dotfile tree:

```bash
./restore.sh --kiro-theme-only
```

## After restoring

The Kvantum template and the Wallbash post-render callback are recorded in the normal backup manifest, so they come back with the snapshot. After a restore, **reselect your current theme** so Kvantum is regenerated from the restored template.

## Keep backups local

`~/.local/state/my-hyde-dots/backups/` contains a copy of your configuration. Keep it out of any folder that syncs to a third party.

## What is never committed

The repository deliberately excludes generated machine state and anything private:

- shell and application histories
- caches
- credentials and KWallet data
- browser profiles
- generated HyDE state
- wallpaper content
- generated Kvantum configuration

`update-snapshot.sh` captures specific files only, never a whole directory of unrelated settings. The Zed capture is the clearest example: it takes `lagc-tech.json` and never the full `settings.json`, so private editor configuration cannot enter the repository.
