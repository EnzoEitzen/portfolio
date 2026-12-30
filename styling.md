# Design System: Portfolio

## Direction
Flat, dark, text-first and personal. No dashboard look, gradients, shadows or rounded cards.
- Overall look: backplaneworks.com (near-black, off-white, one lime accent, mono headings, square buttons).
- Project pages: engineering notebook (big image or model first, then facts and dated notes).
- Home page: yacine.ca (one narrow column, plain lists, some art).

## Colors
| Token | Value | Use |
|---|---|---|
| `--bg` | `#121410` | Page |
| `--surface` | `#191C16` | Code blocks, 3D viewer background |
| `--border` | `#3A3E34` | 1px dividers and frames |
| `--text` | `#E8E9DF` | Headings and body |
| `--muted` | `#9A9D90` | Dates, captions |
| `--accent` | `#D6EBAA` | Links, primary button, focus ring |

## Type
- Headings, labels, buttons: `JetBrains Mono`.
- Body: `Inter`, line-height 1.6.
- Sizes: title 2.5rem, h2 1.5rem, h3 1.125rem, body 1rem, small 0.875rem.

## Layout
- One centered column, max 720px, 1rem side padding.
- 3D viewer and hero images may widen to 960px.
- Spacing in multiples of 8px. Separate sections with space or a 1px line.

## Components
- Primary button: accent background, `--bg` text, square. Secondary: 1px border.
- Links: accent, underlined.
- Project list: one row each with title, one-line summary, tool, year. Optional small thumbnail.
- Stamp: one small starburst label (e.g. "new") at most.
- Art: only my own or with permission.

## Pages
- **Home:** name, one line about me, links, project list.
- **Project:** title, hero (model or photo), Purpose, Description, Objectives, specs as a plain table, repo link, dated build notes.

## 3D
- `<model-viewer>` with `poster`, `reveal="interaction"`, `loading="lazy"`, `camera-controls`, `environment-image="neutral"`.
- KiCad: export GLB. Altium, Fusion, Solid Edge: STEP, then convert with CAD Assistant or FreeCAD.
- `npx @gltf-transform/cli optimize in.glb out.glb --compress draco --texture-compress webp`
- Budget: under 150k triangles, aim under 5 MB, never over 12 MB.
- No auto-rotate with `prefers-reduced-motion`.

## Content fields (`content.json`)
`id`, `title`, `year`, `tool` (kicad, altium, fusion, solidedge), `summary`, `purpose`, `description`, `objectives`, `specs`, `repoUrl`, `posterUrl`, `glbUrl`, `notes` (date, text).

## Quality
4.5:1 text contrast minimum, visible keyboard focus, alt text on images and models, check on a phone.
