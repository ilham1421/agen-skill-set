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
