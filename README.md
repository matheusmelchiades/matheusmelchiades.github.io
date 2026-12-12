# matheusmelchiades.github.io

Personal portfolio of Matheus Maciel, fullstack developer (TypeScript, Node.js, React). Live at [matheusmelchiades.github.io](https://matheusmelchiades.github.io).

## What is here

A static site with no build step. Everything ships as is from the root of `master` through GitHub Pages.

```
index.html             # The whole site: markup, styles and scripts (EN/PT)
og-image.png           # Link preview image (1200x630)
favicon.svg            # MM monogram
apple-touch-icon.png   # Home-screen icon
service-worker.js      # Removes the old Create React App service worker for returning visitors
robots.txt
```

## Design

Built on the **Matt Surf** design system:
- **Hero:** an Indonesian reef wave drawn on canvas, which visitors surf with the mouse or by tapping.
- **Projects:** a quiver of surfboards. Each one opens its project page behind a wave transition.
- **Palette and type:** deep sea teal with one sunset orange, set in Archivo.

Motion stops under `prefers-reduced-motion`.

## Editing

The content lives in arrays near the top of the script in `index.html`:
- `P`: projects
- `J`: jobs
- `STACK`: stack chips
- `TX`: UI text in English and Portuguese

Change them and push to `master`.
