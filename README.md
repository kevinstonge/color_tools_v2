# Color Tools v2

OKLCH-first color workshop: hue wheel picker with channel-locked CHL controls, multi-anchor seeds, and a live palette browser (harmonies, ramps, multi-seed blends, UI theme tokens).

**[Live demo](https://leafy-bombolone-6f2076.netlify.app/)**

## Open locally

Open `color_tools.html` in a browser (no build step). Culori is loaded from CDN.

## Files

| File | Role |
|------|------|
| `color_tools.html` | Main app — picker sidebar + OKLCH palette browser |
| `stage1_picker3.html` | Locked Stage 1 picker (baseline; preserved) |
| `stage1_picker2.html` | Earlier wheel + CHL experiment |
| `stage1_picker.html` | Early OKLCH polar disc prototype |
| `PRE_PLANNING.md` | Design decisions and stage plan |

## Usage notes

- Pick colors with the HSL-shaped wheel; fine-tune with OKLCH **C / H / L** (CHL channel lock).
- Up to **3 anchor slots** seed multi-color palettes.
- Click a swatch to **copy**; **Ctrl+click** (Cmd+click on Mac) to load it into the picker.
- Mobile: use **Picker** to open the collapsible side drawer.
