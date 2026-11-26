<p align="center"><img src="banner.png" alt="hyprtk-shot — part of the hyprtk suite" width="100%" /></p>

# hyprtk-shot

**Part of the hyprtk suite** · version **0.2.5** · [repository ↗](https://github.com/hyprtk/hyprtk-shot) · [changelog ↗](https://github.com/hyprtk/hyprtk-shot/blob/main/CHANGELOG.md)


A Wayland-native screenshot tool for the hyprtk desktop. One keypress freezes
the screen, you drag a box, annotate it, then save, copy, or both.

![The capture overlay](shot-overlay.png)

Built for Hyprland the way Flameshot is built for X11 and Spectacle for Plasma:
the capture comes from `grim` (the compositor's own screencopy protocol), the
selection and annotation happen in a fullscreen overlay that draws the frozen
frame, so the overlay can never photograph itself and nothing needs a portal
prompt.

## What it does

- **Four capture modes** — region, any window on the current workspace (a
  picker, focused first), focused monitor, all outputs. Window capture is a
  geometry crop, so a window that is not on screen cannot be captured.
  Region freezes the focused monitor; the box you draw is the crop. A
  cross-output region comes from `slurp` instead (one toggle in the launcher,
  `--slurp` on the command line).
- **Frozen overlay** — the screen stops while you select, like a still frame.
- **Annotation** — pen, line, arrow, rectangle, ellipse, highlighter, numbered
  step markers, text, blur and pixelate.
- **Selection you can place exactly** — hold `Shift` while dragging for a
  square, nudge the box with the arrow keys (1 px, `Shift` = 10 px), drag any of
  the eight grips to resize after annotating, and undo a selection change the
  same way you undo a stroke.
- **Pin to screen** — keep the finished crop on screen as a floating,
  always-on-top window (`Pin` in the overlay, or `--pin` when opening a file);
  double-click or the close button dismisses it.
- **Save / copy / both** — `wl-copy` for the clipboard, PNG/JPEG/WebP on disk,
  named `hyprtk-YYYY-MM-DD_HH-MM-SS-<mode>.png` under `~/Pictures/Screenshots`.
- **Scriptable** — `hyprtk-shot region --copy`, `--stdout` for pipes, `--json`
  for status, `--list-outputs` to see what grim will target.
- **Theme-aware** — the same pywal/bar palette as the rest of the suite, so a
  wallpaper change repaints the overlay and the launcher.

![The launcher](shot-launcher.png)

## Install

```sh
./install.sh            # ~/.local/share/hyprtk-shot + ~/.local/bin/hyprtk-shot
./install.sh --system   # /usr/local (used by the live ISO)
./install.sh --uninstall
```

Requirements: `python3` + PySide6 (Qt Quick), `grim`, `wl-clipboard`
(`wl-copy`), and libnotify for the "saved" notification. `slurp` is optional:
the overlay is the default region picker, and slurp is only used for
cross-output selection.

Debian/Ubuntu ship PySide6 without the QML bindings; the installer detects that
and builds a private venv, the same fallback the editor and terminal use.

## In this wiki

- **[Configuration](Configuration)**
- **[How it works](How-it-works)**
- **[Use](Use)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-shot#install); the wiki keeps the longer-form notes.
