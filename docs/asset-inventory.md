# Asset Inventory

All artwork and animation files are unchanged copies from `widgets-ww/wg225-blood-circulation`. Filenames and formats are preserved. The JSON compositions were parsed and checked for valid Lottie fields; all referenced image layers are embedded as data URIs, so the package needs no extra animation image files.

## Images and SVGs

| Candidate path | Original filename | Purpose |
|---|---|---|
| `assets/images/bg.svg` | `assets/bg.svg` | Cyan patterned page background. |
| `assets/images/layout.svg` | `assets/images/layout.svg` | Graphics-team activity artboard and visual layout reference. |
| `assets/images/diagram.svg` | `assets/images/diagram.svg` | Static circulation diagram artwork. |
| `assets/images/diagram-anim.svg` | `assets/images/diagram-anim.svg` | Alternate circulation diagram artwork for animated-flow treatment. |
| `assets/images/button-location-icon.svg` | `assets/images/button-location-icon.svg` | Location-pin icon for controls/flags. |
| `assets/images/diagram-location-icon.svg` | `assets/images/diagram-location-icon.svg` | Diagram location marker. |
| `assets/images/diagram-location-icon_01.svg` | `assets/images/diagram-location-icon_01.svg` | Alternate diagram marker artwork. |
| `assets/images/diagram-location-icon_02.svg` | `assets/images/diagram-location-icon_02.svg` | Alternate diagram marker artwork. |
| `assets/images/step-number_01.svg`–`step-number_06.svg` | Same | Numbered route-step artwork. |
| `assets/images/step-number-table.svg` | `assets/images/step-number-table.svg` | Route progress/table artwork. |

## Animation files

| Candidate path | Original filename | Purpose and validation |
|---|---|---|
| `assets/animations/circulation.json` | `assets/JSON/circulation.json` | 380×750, 30 fps, 911-frame guided blood-flow animation. Valid JSON/Lottie structure; image assets embedded. |
| `assets/animations/loop-circulation.json` | `assets/JSON/loop-circulation.json` | 380×750, 30 fps, 24-frame looping blood-cell animation. Valid JSON/Lottie structure; image assets embedded. |
| `assets/animations/lottie.js` | `js/lottie.js` | Bundled Lottie renderer only; it is a supporting runtime library, not widget implementation code. |

## Fonts

`assets/fonts/Roboto-Black.ttf`, `Roboto-Bold.ttf`, `Roboto-ExtraBold.ttf`, `Roboto-Medium.ttf`, `Roboto-Regular.ttf`, and `Roboto-SemiBold.ttf` are unchanged copies from `assets/font/`. They are optional visual assets.

Preserve all supplied graphics and Lottie JSON files unchanged. Use the JSON paths from the functional specification with the renderer; run the widget from a local HTTP server for JSON requests. No production HTML, CSS, application JavaScript, content-data file or reference solution is included.
