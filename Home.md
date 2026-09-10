# My HyDE dots

A personal, update-safe overlay for [HyDE](https://github.com/HyDE-Project/HyDE) on Arch Linux.

This repository stores **only user-owned overrides**. It does not fork or overwrite HyDE's shared runtime under `~/.local/share/hyde`, `~/.local/share/hypr` or `~/.local/lib/hyde`, so upstream HyDE updates keep working.

- **Repository:** <https://github.com/IGUNUBLUE/My-HYDE-dots>
- **Read first:** [README](https://github.com/IGUNUBLUE/My-HyDE-dots#readme) · [SECURITY.md](https://github.com/IGUNUBLUE/My-HyDE-dots/blob/main/SECURITY.md) · [AGENTS.md](https://github.com/IGUNUBLUE/My-HYDE-dots/blob/main/AGENTS.md)
- **Latest release:** [v1.0.0](https://github.com/IGUNUBLUE/My-HyDE-dots/releases/tag/v1.0.0)

## Requirements

- Arch Linux, or a derivative that uses the official repositories.
- An installed and updated [HyDE](https://github.com/HyDE-Project/HyDE). Install HyDE first: this overlay deliberately assumes its contracts.
- `sudo` for the package step, and `hyprcursor-util` for the native cursor build.

## Quick start

```bash
git clone git@github.com:IGUNUBLUE/My-HyDE-dots.git
cd My-HyDE-dots
./install.sh --dry-run     # prints every action, changes nothing
./install.sh               # applies the overlay, backing up whatever it replaces
```

To supply a wallpaper during installation:

```bash
MY_HYDE_WALLPAPER=/absolute/path/image.png ./install.sh
```

Roll back at any time with `./restore.sh`. See [Backup](Backup).

## What this overlay provides

| Area | Summary |
| --- | --- |
| Themes | Native `LAGC Tech Dark` and `LAGC Tech Light`, plus a `Material Sakura Polished` Qt-menu variant |
| Editors | A Kiro IDE theme extension and a Zed local theme family |
| Cursors | `Future-cyan` in both native Hyprcursor and XCursor form, pinned and reviewed |
| Displays | Monitor layout, Waybar geometry, and a dual-screen DDC/CI brightness popup |
| Terminal | Kitty font and transparency overrides; Noto Sans across GTK, Qt, notifications and Waybar |
| Shell | Clean Zsh startup and tool paths, while HyDE keeps Starship and Oh My Zsh |
| Behaviour | A documented Hypridle mitigation for the Hyprlock 0.9.6 input issue |

## Wiki contents

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Prerequisites, every `install.sh` flag, what gets backed up |
| [Themes](Themes) | LAGC Tech, Material Sakura Polished, Kiro and Zed themes, switching safely |
| [Cursors](Cursors) | Future-cyan, pinned revisions, size and hotspot decisions |
| [Displays](Displays) | Monitor layout, Waybar geometry, brightness popup, porting to other hardware |
| [Backup](Backup) | Where backups live, how to restore, what is deliberately never committed |
| [Troubleshooting](Troubleshooting) | Common failures and the reasoning behind the non-obvious mitigations |
| [Conventions](Conventions) | Upstream boundary, repository memory, and the `check.sh` gate |
| [Security](Security) | Scope, reporting channel, and the guarantees this overlay upholds |

## Upstream

This overlay is not affiliated with HyDE. It targets HyDE's documented user-owned override points. Reports about HyDE itself belong to [HyDE-Project/HyDE](https://github.com/HyDE-Project/HyDE).
