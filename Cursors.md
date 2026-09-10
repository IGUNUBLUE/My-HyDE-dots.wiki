# Cursors

The default cursor is `Future-cursors`: the GPLv3 `Future-cyan` theme, in both native Hyprcursor and XCursor form.

## Pinned revisions

| Component | Upstream | Pinned at |
| --- | --- | --- |
| XCursor theme | [Future-cursors](https://github.com/yeyushengfan258/Future-cursors) | `587c14d2f5bd2dc34095a4efbb1a729eb72a1d36` |
| Hyprcursor port | [Future Cyan Hyprcursor](https://gitlab.com/Pummelfisch/future-cyan-hyprcursor) | `cf4126d17f4520aceb688d8a60daca4a1f0b9e80` |

Both revisions were chosen deliberately: the XCursor revision explicitly improves hotspot consistency.

## What is tracked, and what is not

- The **reviewed compiled XCursor payload**, its license and its provenance are tracked under `dotfiles/.local/share/icons/Future-cursors/`.
- The **Hyprcursor SVG working source** is tracked under `cursor-sources/Future-cyan-hyprcursor/` and compiled locally with `hyprcursor-util` during installation.

Installation therefore never downloads or executes third-party code.

## Size 42

`Future-cursors` is selected at logical size **42** everywhere: HyDE, native Hyprcursor, the login environment, GSettings, XCursor and both user default aliases.

That number is the result of testing on mixed-scale outputs. On the scale-1.0 external monitor, **36 was too small** and **48 appeared oversized and blurred**.

## Hotspot corrections

The overlay uses a single `Future-cursors` identifier for both formats, and adjusts the native arrow and link-pointer hotspots to the corrected original ratios. Hotspot acceptance is still a manual test.

## Acceptance test

Hotspot acceptance requires clicking small targets, not just looking at the cursor. Check the arrow, link, text and resize shapes on **both** monitors.

Existing applications can retain their inherited cursor environment, so **log out and back in after the first installation** before judging every GTK or XWayland client. A client still showing the old cursor before the session restart is expected behaviour, not a bug.

## References

- [HyDE main configuration](https://hydeproject.pages.dev/en/configuring/config_toml/)
- [HyDE cursor guidance](https://github.com/HyDE-Project/HyDE/discussions/624)
- [Future-cyan on gnome-look](https://www.gnome-look.org/p/1465392)
