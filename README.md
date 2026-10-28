# colorimot

A single-file palette generator that uses real colour-harmony maths instead of five random
RGB values. Vanilla HTML/CSS/JS, no build step, no dependencies, no network requests.

## What it does

- Generates five-colour palettes in **OKLCH**, so lightness and chroma changes look even to
  the eye rather than to the RGB cube.
- Six harmony strategies (analogous, monochrome, complementary, split-complementary,
  triadic, curated with a neutral and an accent), plus six moods that change the ranges
  rather than swapping in presets.
- Rejects unbalanced candidates: colours too close together, flat lightness, five shouting
  hues, a single chroma outlier, accidental near-blacks, and hues that drift away from the
  strategy.
- Lock any colour (or all five) and the rest is generated around your choice.
- A Style modal picks the mood, the palette type (analogous, monochromatic, complementary,
  split, triadic, curated) and the app appearance (auto/light/dark). Settings apply to the
  next Generate.
- One Share button holds everything: share the palette as an image, copy the HEX codes, copy
  CSS variables, download a PNG, or copy the link.
- A mockup preview applies the palette to three real interfaces (app screen, landing page,
  dashboard), choosing which colour is background, surface, ink and accent by lightness and
  contrast - no invented colours.
- Saved palettes: store the ones you like with their own names, load or delete them later.
- Shades & tints for any colour: ten gamut-safe steps on the same hue, one tap to apply.
- Undo/redo, localStorage persistence, and a URL palette always wins over stored state.

## Keyboard

- `Space` — new palette (ignored while typing)
- `Ctrl/Cmd + Z` — undo, `Ctrl/Cmd + Shift + Z` (or `Ctrl + Y`) — redo

## Deploy

Upload `index.html` to Netlify Drop. That is the entire project.
