# Security

The authoritative document is [`SECURITY.md`](https://github.com/IGUNUBLUE/My-HYDE-dots/blob/main/SECURITY.md) in the repository root. This page is a summary.

## Reporting

**Do not open a public issue for a security problem.** Use GitHub's private vulnerability reporting:

<https://github.com/IGUNUBLUE/My-HYDE-dots/security/advisories/new>

Private vulnerability reporting is enabled on this repository, so that form is live.

A useful report includes the file and commit, a reproduction with the exact command and environment, the impact and whether it requires `sudo`, and any suggested fix.

Acknowledgement is targeted within 7 days, and an initial assessment within 14 days. This is a personal project, with no support contract and no bug bounty.

## Scope in one line

Anything in this repository that **executes or changes your system**: the four shell scripts, the Python tools in `tools/`, the helpers in `dotfiles/.local/bin/`, `cursor-sources/` and its `hyprcursor-util` build, the installed themes and Wallbash callbacks, and the CI workflow definition.

The findings that matter most are command injection reaching a shell, an `rm -rf` acting on an unvalidated path, privilege escalation beyond the documented `sudo pacman` package step, an introduced remote fetch or unpinned dependency, and a secret that the snapshot tooling could commit.

## Out of scope

HyDE upstream, the bundled GPLv3 cursor assets, the software consuming these dotfiles (Kiro IDE, Zed, Kitty, Waybar, Dunst, Kvantum, Rofi, Hyprlock, Hypridle), the Arch packages listed in `packages.arch`, and anything that already requires control of your user account or `~/.config`.

## Guarantees

- **No remote code execution at install time.** No script downloads or pipes remote content into a shell. Cursor sources are tracked here and compiled locally, and packages come from the official Arch repositories through `pacman`.
- **Backups before writes.** Every replaced file or managed tree is copied to `~/.local/state/my-hyde-dots/backups/` first, and `restore.sh` reverts to it.
- **No shared HyDE runtime is overwritten.**
- **No secrets in the repository.** `check.sh` refuses to pass when it finds a private key, a GitHub token, or a `password=`, `token=` or `api_key=` assignment, and `update-snapshot.sh` excludes histories, caches, credentials, KWallet and browser profiles.

## Repository security settings

| Setting | State |
| --- | --- |
| Private vulnerability reporting | enabled |
| Secret scanning | enabled |
| Push protection | enabled |
| Code scanning | Codacy analysis on `main` |
| Dependabot alerts | not enabled |

## Privileges

`install.sh` calls `sudo pacman -S --needed` for the packages in `packages.arch`. Everything else runs as your user. Review that list, or use `./install.sh --skip-packages` to install nothing.
