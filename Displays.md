# Displays

## Target hardware

The Hyprland override targets one specific machine:

| Display | Identifier | Scale | Position |
| --- | --- | --- | --- |
| Laptop panel | `eDP-1` | `1.25` | default |
| External | `LG ULTRAGEAR` | `1` | `1536x0` |

DDC/CI model name: `LG ULTRAGEAR`.

## Porting to other hardware

Two files are hardware-specific and must be edited **before** installing on a different machine:

- `dotfiles/.config/hypr/hyprland.lua`
- `dotfiles/.local/bin/hyde-brightness-panel`

## Monitor layout and Hyprland behaviour

Beyond the layout itself, the override carries Spanish keyboard layouts, gaps, rounding, opacity and faster animations than HyDE's defaults. `~/.config/hypr/hyprland.lua` is HyDE's preserved Lua override, so it is the sanctioned place for those changes.

## Waybar geometry

The custom Waybar layout is a compact, transparent design at a historical **22-pixel height**, with scoped GTK minimum-size overrides.

Height across displays is the fragile part: the 22 px value and the GTK overrides were tuned together, so changing one without the other breaks the bar on one of the two monitors. **Mixed-scale display validation is mandatory** after any change: verify height and alignment on the scale-1.25 panel and the scale-1.0 external at the same time.

Custom Waybar layouts and modules live under `~/.config/waybar/`.

## Brightness popup

A dual-screen brightness popup drives both the laptop panel and the `LG ULTRAGEAR` through DDC/CI. It stays open during focus transfer, so it does not dismiss before you have finished adjusting.

## Hypridle and locking

`~/.config/hypr/hypridle.conf` is HyDE's preserved idle override. The overlay keeps the 60-second dimming but disables automatic lock, DPMS-off and suspend, because of the Hyprlock 0.9.6 input issue. See [Troubleshooting](Troubleshooting) before re-enabling locking.
