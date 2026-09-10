# Themes

The overlay ships three theme surfaces for the desktop and two for editors. None of them fork or overwrite HyDE's shared runtime: they use HyDE's own theme-switch, Wallbash, Waybar, Kitty and Rofi contracts.

## LAGC Tech Dark and LAGC Tech Light

Two native HyDE themes derived from the lagc-tech palette: midnight, frost, cobalt, cyan and ember.

```bash
hyde-shell theme.switch -s "LAGC Tech Dark"
hyde-shell theme.switch -s "LAGC Tech Light"
```

- GTK base: the existing `Catppuccin-Mocha` (dark) and `Catppuccin-Latte` (light) assets.
- Dunst and Kvantum are driven through HyDE's standard Wallbash templates, so no shared HyDE file is overwritten.
- **No wallpaper content is committed.** When a wallpaper is already available, `install.sh` creates a reversible `wall.set` link for each theme; otherwise supply one with `MY_HYDE_WALLPAPER`. See [Installation](Installation).

### The Rofi selection callback

A user-owned Wallbash post-render callback runs after the shared opaque-Rofi template and makes the Light theme's Rofi window-switcher selection Signal Cyan (`#17D7E8`) with Midnight text (`#061B2B`). It deliberately leaves Kvantum's Cobalt highlight and link roles alone.

## Material Sakura Polished

A reversible variant of HyDE's `Material Sakura` theme, with clearer icon-bearing Qt context menus and moderate spacing. It preserves HyDE's Kvantum/Wallbash pipeline.

- The original `Material Sakura` theme is left untouched.
- HyDE's generated `~/.config/Kvantum/wallbash` files are left untouched.
- The derived theme lives under `~/.config/hyde/themes/Material Sakura Polished`.

To apply only the Qt menu preferences:

```bash
./install.sh --qt-menu-only --skip-packages
```

New Qt windows pick these up. GTK menus and browser-owned menus are outside this customization, and the shadow shape still comes from the active theme SVG. The old Material Sakura Polished copy may remain locally for rollback, but is no longer needed.

## Kiro IDE themes

A VS Code-compatible extension with selectable `LAGC Tech Dark` and `LAGC Tech Light`. The installer does not copy files into Kiro's private extension directory: it builds a temporary VSIX and passes it to Kiro's supported CLI.

```bash
./install.sh --kiro-theme-only
```

The normal `./install.sh` flow installs or updates the same extension whenever the `kiro` CLI is available. In Kiro, use **Preferences: Color Theme** (`Ctrl+K`, then `Ctrl+T`). To remove only this extension:

```bash
./restore.sh --kiro-theme-only
```

## Zed themes

Zed loads local theme families from `~/.config/zed/themes/`. The overlay installs `lagc-tech.json` there and merges only its `theme.light` and `theme.dark` selections into the existing `~/.config/zed/settings.json`. Unrelated editor, agent, language and credential settings are untouched, and your current theme mode is preserved, or defaults to `system` for a new settings file.

```bash
./install.sh --zed-theme-only
```

Preview either appearance with Zed's Theme Selector (`Ctrl+K`, then `Ctrl+T`). The theme source is tracked at `dotfiles/.config/zed/themes/lagc-tech.json`; `update-snapshot.sh` captures only that file and never the full settings file, so private Zed configuration cannot enter this repository.

## After a restore

The template and callback are recorded in the normal backup manifest. After `./restore.sh`, reselect your current theme so Kvantum is regenerated from the restored template. No wallpaper or generated Kvantum configuration is stored in Git.
