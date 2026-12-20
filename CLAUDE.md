# Glickarden

Single-file canvas game: everything lives in `index.html`. Pushing `main` to swoonjet/glickarden publishes glickarden.jontoews.com.

## Rules for changes

- **Every interaction and event makes a sound.** Give each new action, event, button or creature behaviour its own `voice()` or `oneShot()`. As a safety net, `toast()`, button clicks and `startEvent()` call `ensureSound()`, which plays a soft cue if nothing else sounded. Use `toast(msg, 'nope')` for refusals and failed actions.
- **No doubled tones from overlapping translucent shapes.** Draw a compound shape as one path with one fill, or draw it opaque on a scratch canvas and fade it as one piece. `drawGraft()` and the whale both work this way.
- Keep phones fast. Expensive full-screen effects go to CSS layers (`#grain`, `#grade`) or low-res canvases (the shadow and the lightmap). Check frame time at 390×844 before pushing.
