# Installation

## Prerequisites

| Requirement | Why it is needed |
| --- | --- |
| Arch Linux, or a derivative using the official repositories | `install.sh` installs packages through `pacman` |
| [HyDE](https://github.com/HyDE-Project/HyDE) installed and updated | the overlay targets HyDE's user-owned override points and expects its contracts |
| `sudo` access | only for the package step, `sudo pacman -S --needed` |
| `hyprcursor-util` | compiles the native `Future-cyan` cursor from the tracked SVG source |

Install HyDE **first**. This overlay does not bootstrap HyDE.

## Steps

1. Install or update official HyDE.
2. Optional: restore the Nextcloud wallpaper folder, if you use one.
3. Clone the overlay and inspect what it would do:

```bash
git clone git@github.com:IGUNUBLUE/My-HyDE-dots.git
cd My-HyDE-dots
./install.sh --dry-run
```

4. Apply it:

```bash
./install.sh
```

`--dry-run` prints every action and changes nothing. Read the output before the real run.

## Command line flags

| Flag | Effect |
| --- | --- |
| `--dry-run` | print every action, apply nothing |
| `--skip-packages` | skip `pacman` entirely |
| `--qt-menu-only` | apply only the Qt menu preferences (implies `--skip-packages`) |
| `--kiro-theme-only` | install only the Kiro IDE theme extension (implies `--skip-packages`) |
| `--zed-theme-only` | install only the Zed local theme family (implies `--skip-packages`) |
| `-h`, `--help` | print usage |

Only one of `--qt-menu-only`, `--kiro-theme-only` or `--zed-theme-only` may be used at a time; the installer refuses the combination.

## Choosing a wallpaper

```bash
MY_HYDE_WALLPAPER=/absolute/path/image.png ./install.sh
```

No wallpaper content is committed to this repository. When a wallpaper is already available, the installer creates a reversible `wall.set` link for each LAGC Tech theme instead.

## What the installer does

- Installs the packages listed in `packages.arch`, through `sudo pacman -S --needed`.
- **Backs up every file or managed tree it is about to replace** into `~/.local/state/my-hyde-dots/backups/`.
- Installs the pinned `Future-cursors` XCursor payload and compiles the native Hyprcursor source with `hyprcursor-util`.
- Prepares the user Kvantum template from the installed HyDE.
- Selects the custom Waybar layout through HyDE's own commands.
- Builds and installs the Kiro theme extension through Kiro's own VSIX CLI, when the `kiro` CLI is available.

It never downloads or executes remote code, and it never writes to `~/.local/share/hyde`, `~/.local/share/hypr` or `~/.local/lib/hyde`.

## After installing

- **Log out and back in.** Applications can retain an inherited cursor environment, so GTK and XWayland clients may keep the old cursor until the session restarts.
- Run the validation gate to confirm the machine matches the repository:

```bash
./check.sh
```

- Review [Cursors](Cursors) for the hotspot acceptance test, and [Displays](Displays) if your hardware differs from the machine this overlay targets.

## Reverting

```bash
./restore.sh
```

See [Backup](Backup) for snapshot selection and the post-restore theme step.
