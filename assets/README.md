# Illustrations

The four illustrations in the [main README](../README.md) are hand-written SVG files. They load no fonts, scripts, or external images.

| File | What it shows |
| --- | --- |
| [product-page-map.svg](product-page-map.svg) | One product page with a numbered pin for each skill |
| [state-machine.svg](state-machine.svg) | A switcher that steps the Reviews panel through four states |
| [shadcn.svg](shadcn.svg) | A dialog assembled from components the project already has |
| [web-perf.svg](web-perf.svg) | A request timeline where the photo loads last |

## How the animation works

Each file animates with CSS in its own `<style>` block. Every animation switches off under `prefers-reduced-motion: reduce`, and each file falls back to a complete still frame.

Class names and IDs carry a prefix for each file (`pm-`, `sm-`, `sh-`, and `wp-`), so several files can be inlined on one page without clashing.

## Edit an illustration

1. Open the SVG in a browser and in a text editor, side by side.
2. Keep the text inside the SVG to short labels. Anything a reader must know also belongs in the README text and in the image's alt text.
3. Check the result on a light and a dark background, and once with reduced motion switched on.

## Palette

Each skill keeps one color family on the map and in its own illustration:

| Skill | Background | Accent | Map pin |
| --- | --- | --- | --- |
| `/state-machine` | `#d8efe4` | `#1f6a4f` | `#9be3c3` |
| `/shadcn` | `#ede6f9` | `#5b3f8c` | `#cdb9f7` |
| `/web-perf` | `#f8eacb` | `#8a5210` | `#f4cf7a` |

The map itself sits on `#15272f`, with the page drawn in `#fbf8f1`.
