# Digital Bouquet 💐

A 3D bouquet of red and white lilies, closed lily buds and red roses, wrapped in cream paper with a red ribbon. It is built entirely from code, with no images or 3D models. Every petal is a cloud of tiny square "stitches" worked out with math and drawn with WebGL.

**Open `index.html` in any browser.** It needs no install, build step or internet connection.

## What it does
- The bouquet assembles itself out of a stream of glittering dust, with a blue butterfly leading the way.
- After that, the camera slowly sways and zooms into the flowers.
- Lilies have 6 curved petals with freckles, stamens and a pistil. Roses have 17 petals arranged by the golden angle.
- The flowers are spread evenly over the dome, and the closed buds sit in the gaps between them.

## Controls
| Action | Result |
| --- | --- |
| Drag | Rotate |
| Scroll / pinch | Zoom |
| Double-click or `R` | Replay the build animation |
| `A` | Turn the automatic camera on or off |

## URL options
- `?to=Name` shows "for Name ♡" above the bouquet.
- `?spacing=0.012` packs the points closer together for a finer look. The default is `0.016`.
- `?seed=3` gives a different arrangement.

Example: `index.html?to=Sarah`

## Changing it
Everything is in `index.html`:
- **Colors:** `RED_LILY`, `WHITE_LILY`, `ROSE_PALETTES`, the wrap's `paper` colors and `RIBBON`.
- **How many of each flower:** `RED`, `WHITE`, `ROSES` and `BUDS`.
