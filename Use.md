# Use

| Action | How |
|---|---|
| Launcher | `hyprtk-shot` |
| Region → annotate | `hyprtk-shot region` (keyboard: `Print`) |
| Focused window | `hyprtk-shot window` |
| A specific window | `hyprtk-shot window --window 0x55b1…` |
| Focused monitor | `hyprtk-shot output` |
| All outputs | `hyprtk-shot full` |
| Reopen the last capture | `hyprtk-shot last` |
| Open any image in the editor | `hyprtk-shot open shot.png` |
| Region across every output | `hyprtk-shot region --slurp` |
| Pin a capture on screen | `hyprtk-shot open shot.png --pin` |
| Straight to clipboard | `hyprtk-shot region --copy --no-edit` |
| Straight to a file | `hyprtk-shot full --save ~/Pictures/shot.png --no-edit` |
| Pipe it | `hyprtk-shot output --stdout > shot.png` |
| Status / scripting | `hyprtk-shot window --no-edit --json` |

In the overlay the first step is the region: the screen freezes with only the
crosshair and a "Drag to select a region" hint. Drag the box (hold `Shift` for a
square; move it by dragging inside; nudge it with the arrow keys, `Shift` =
10 px), and once it exists the annotation toolbar appears with `Select` active.
Then annotate, and `Enter` saves and copies (`Ctrl+S` saves, `Ctrl+C` copies,
`Pin` leaves it on screen); right-click or `Ctrl+A` chooses the whole screen,
`Ctrl+Z`/`Ctrl+Shift+Z` undo/redo (selection changes and `Clear` too), `Esc`
cancels. Until a region is chosen, `Enter` does nothing — it cannot capture the
whole screen by accident.
Tool shortcuts are `V` select, `P` pen, `L` line, `A` arrow, `R` rectangle,
`E` ellipse, `H` highlighter, `M` step marker, `T` text, `B` blur, `X` pixelate.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-shot)
