# How it works

```
hyprtk_shot/
  capture.py   grim argv + hyprctl monitors/clients parsing (no Qt)
  annotate.py  Shape model + QPainter renderer (preview and final share it)
  selection.py selection maths: square, clamp, nudge, resize
  canvas.py    QQuickPaintedItem: fit, select, drag, draw, veil
  store.py     naming, save, clipboard, history
  settings.py  validated config file
  palette.py   pywal/bar theme → tokens
  bridge.py    QML facade: session, snapshot undo/redo, save/copy, recents
  cli.py       modes and flags, no-editor path
  app.py       QGuiApplication + QQmlApplicationEngine (overlay, launcher, pin)
  qml/         Main.qml (launcher, overlay window, toolbar)
```

The three pieces that carry the weight:

1. **Capture first, then draw.** `grim` returns PNG bytes; the app decodes them
   into a `QImage` and shows that image in a fullscreen window. No live
   compositing, no recursion, no compositor-specific screencopy widget.
2. **Image coordinates, not screen coordinates.** Every mouse point is mapped
   through the fit transform into image pixels; the selection *is* the crop.
   Annotations are clamped into it, so what you see is what gets written.
3. **One renderer.** `annotate.render()` writes the file and `canvas.paint()`
   previews with the same `paint_shape()`, so a stroke cannot look one way and
   save another.

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-shot)
