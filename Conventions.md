# Conventions

This repository is maintained by coding agents as well as by hand, so the boundaries are written down rather than assumed.

## The upstream boundary

`AGENTS.md` defines the upstream boundary, the safe change workflow, component-specific rules and the required validation. Any agent maintaining or applying this overlay is expected to follow it.

The core rule: store **only user-owned overrides**. Never fork or overwrite HyDE's shared runtime under `~/.local/share/hyde`, `~/.local/share/hypr` or `~/.local/lib/hyde`. Write to HyDE's documented override points instead:

| Path | Role |
| --- | --- |
| `~/.config/hypr/hyprland.lua` | HyDE's preserved Lua override |
| `~/.config/hypr/hypridle.conf` | HyDE's preserved idle override |
| `~/.config/hyde/config.toml` | HyDE's preserved user configuration |
| `~/.config/waybar/` | custom Waybar layouts and modules |
| `~/.config/kitty/kitty.conf` | the preserved Kitty override; HyDE owns `hyde.conf` and `theme.conf` |
| `~/.config/zsh/user.zsh` | the preserved Zsh customization point |
| `~/.config/hyde/themes/` | derived themes, for example `Material Sakura Polished` |

## Repository memory

Durable operational decisions and incident mitigations live in `memory/`, not in chat history:

- `memory/index.md` — the index. Read it and the relevant active entries before changing a component.
- `memory/template.md` — the template for new memories.
- `memory/decisions/` — decisions that govern how things are done.
- `memory/incidents/` — incident mitigations and their reasons.

Resolve old decisions rather than deleting them, so a future installation retains the reason behind an important safeguard. The memory is portable and reviewable, and it deliberately excludes chat history, secrets and generated machine state.

## The change workflow

```bash
./update-snapshot.sh   # capture the current machine state into dotfiles/
./check.sh             # the gate: invariants and the secret scan
git diff               # always read the diff
git add .
git commit -m "..."
git push
```

Never commit without reading the diff. `update-snapshot.sh` also sets the executable bit on the three `dotfiles/.local/bin/` helpers as part of the capture.

## Continuous integration

`.github/workflows/codacy.yml` runs a Codacy analysis on pushes to `main` and uploads SARIF to GitHub code scanning.

Be aware of the noise floor. The CSS analyzers flag Wallbash template tokens such as `@wb-act-bg` as invalid CSS, and the shell analyzer flags the deliberate single-quoted regex literals in `check.sh`. Those are false positives caused by this repository's templating, not defects. Treat the Python security findings, from Bandit, as the ones worth reading.

## Security

Scope, reporting channel and the guarantees this overlay upholds live in [Security](Security) and in [`SECURITY.md`](https://github.com/IGUNUBLUE/My-HYDE-dots/blob/main/SECURITY.md).
