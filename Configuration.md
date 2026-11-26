# Configuration

`~/.config/hyprtk-shot/config.json`, written by the launcher and by every
setting the overlay changes:

| key | meaning |
|---|---|
| `mode` | default capture mode |
| `picker` | region selection: `overlay` (default) or `slurp` (cross-output) |
| `delay` | seconds before the freeze (0–30); a countdown window is shown |
| `copy`, `save` | act after capture |
| `dir` | save directory (empty = `~/Pictures/Screenshots`) |
| `format`, `quality` | `png`/`jpg`/`webp`, 40–100 |
| `cursor` | include the pointer |
| `annotate` | open the overlay (`false` = straight to disk) |
| `dim` | how far the outside of the selection is darkened |
| `tool`, `color`, `stroke` | last annotation brush |
| `notify` | desktop notification after save |

Captures are also logged to `~/.config/hyprtk-shot/history.jsonl` so the
launcher can list recent files.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-shot)
