# Color Tools v2 — Pre-Planning & Build Plan

**Status:** Stage 1 **complete and locked** · next: Stage 2 / palette foundation  
**Location:** `color_tools_v2/` (greenfield; not a clone of v1)  
**Updated:** 2026-07-13  
**v1 reference:** `color_tools/` (inspiration only)

> **For future sessions:**  
> 1. Read **§A Decisions** and **§B Stage plan**.  
> 2. **Canonical picker (do not regress):** `stage1_picker3.html` — extend this file (or fork from it).  
> 3. Leave earlier experiments alone unless migrating intentionally:  
>    - `stage1_picker.html` — OKLCH polar disc prototype  
>    - `stage1_picker2.html` — wheel + CHL (pre–channel-lock)  
> 4. No React. Palette browser / visualizers come next.

---

## A. Decisions locked

### A.1 Color foundation

| Decision | Choice |
|----------|--------|
| **Working color space** | **OKLCH** (Oklab polar form) for CHL controls, export, and **future palette generation** |
| **Why** | Perceptually uniform lightness → better ramps, harmonies, and theme tokens than HSL; CSS-native via `oklch()` |
| **Wheel geometry** | **HSL-shaped** (hue ring + S×L square) — familiar v1 interaction; OKLCH is the fine-tune / math layer, not the polar disc |
| **Display gamut** | **sRGB** — CHL chroma is clamped to in-gamut ceiling per L/H via Culori `clampChroma` |
| **Wide gamut (later)** | Optional P3 / dual swatch — not required yet |

### A.2 Primary color picker UX (locked — Stage 1)

**Implemented and approved** in `stage1_picker3.html`. Not the multi-plane UI of [oklch.com](https://oklch.com/). Not the early constant-L OKLCH disc prototype.

```
┌─────────────────────────────────┐
│   hue ring · S×L square (HSL)   │  ← drag ring = H; drag square = S (Y), L (X)
│            ●  ●                 │
└─────────────────────────────────┘
        [ A1 ] [ A2 ] [ A3 ]        ← up to 3 anchor colors (empty / set / clear)
   [Hex|HSL|RGB|OKLCH]  [ value ]   ← single field + format toggle
   HSL  H ── S ── L ──              ← each channel locked while sliding
   CHL  C ── H ── L ──              ← OKLCH; channel-locked authority buffer
```

| Control | Maps to | Interaction |
|---------|---------|-------------|
| **Hue ring** | HSL **H** | Drag on ring; only H changes |
| **Inner square** | HSL **S** (Y, top→bottom), **L** (X, left→right) | Drag in square; H stays locked |
| **HSL sliders** | H, S, L | One channel at a time; drive ring/square indicators |
| **CHL sliders** | OKLCH **C**, **H**, **L** | One channel at a time; **OKLCH authority buffer** so C does not scramble H/L |
| **C range** | Max in-gamut chroma at current OKLCH L/H | Slider `max` + track match ceiling (no fake full 0–0.4 wall) |
| **Value row** | hex / hsl / rgb / oklch | Mode toggle + one editable field (paste/Enter) |
| **Anchors (×3)** | Future multi-seed palettes | Click = active slot picker edits; empty = checkerboard; × = clear |
| **Layout** | Full viewport height | No vertical scroll while picking; wheel scales into remaining space |

**Critical math rule (Stage 1 lock-in):**

- Dual state: **HSL** for wheel geometry, **OKLCH** for CHL + palette-ready values.
- `authority = 'hsl' | 'oklch'`: last edit side is source of truth for its own readouts.
- CHL edits **must not** round-trip through HSL for the CHL UI (that remaps hue/lightness).  
  Sliding **C** only mutates `oklch.c`; H and L stay exact. Soft-clamp **C only** when H or L hits a lower sRGB ceiling.
- Culori via CDN for conversions + `clampChroma`.

**Explicit non-goals still held:**

- No L–C / L–H / C–H triple charts (oklch.com style) as primary UI  
- No free 3D rotate-to-pick as primary  
- No React / component framework  
- No full palette browser UI yet (anchors are the seed API)

### A.3 Tech stack (agent-friendly, expand-later)

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **UI framework** | **None — vanilla HTML / CSS / JS** | Easy multi-session agent work; no build step for Stage 1 |
| **Canonical Stage 1 file** | **`stage1_picker3.html`** | Single-file app; open in browser |
| **Picker rendering** | **Canvas 2D** (base + UI layers) | Hue ring (conic) + S/L square; rAF; DPR-aware |
| **WebGL / Three.js** | **Not for core picker** | Reserve for later nebula / 3D map visualizers |
| **Color math** | **[Culori](https://culorijs.org/)** CDN (`converter`, `formatHex`, `parse`, `clampChroma`) | Correct OKLCH ↔ HSL/RGB + gamut ceiling |
| **Build tooling** | **None for Stage 1**; optional Vite later when multi-file | Matches “standalone first” |
| **Debug API** | `window.colorTools` | `getAnchors()`, `getActiveAnchor()`, `getState()`, `getOklch()`, `getAuthority()` |

### A.4 Product direction (still on track)

- OKLCH foundation enables strong **palette / harmony** features next  
- **Mobile-friendly**, **desktop-dense** layout when multi-pane lands  
- Future: harmony families + parameters, nebula visualizer, UI theme mock, export  
- **Not** a clone of v1 React app — greenfield only  
- **1–3 anchor colors** already modeled for multi-seed palette math later  

---

## B. Staged development plan

Build in order. Each stage should leave something demoable in the browser.

### Stage 1 — Hue wheel picker + CHL (standalone)  ← **DONE / LOCKED**

**Canonical file:** `color_tools_v2/stage1_picker3.html`

**Goal (met):** Full-viewport, touch-friendly HSL wheel picker with HSL + OKLCH (CHL) fine controls, single value field, and 1–3 anchor slots.

**File lineage (historical only — do not treat as current):**

| File | Role |
|------|------|
| `stage1_picker.html` | Early OKLCH polar C×H disc + L slider (superseded UX) |
| `stage1_picker2.html` | Wheel + anchors + value toggle; CHL still scrambled via HSL round-trip |
| **`stage1_picker3.html`** | **Locked.** Channel-locked OKLCH authority + gamut-aware C max |

**Done when (met):** Open HTML → pick with wheel/sliders → CHL C does not jumble H/L → anchors selectable/clearable → no vertical scroll fighting the picker → value formats pasteable.

**Out of scope for Stage 1 (still true):** full harmony browser, shading explorer, nebula, theme mock, multi-file app structure, Three.js, React, persistence, URL state.

---

### Stage 2 — Picker completeness & dual-pane shell  ← **next build session**

**Goal:** Tool-quality chrome around the locked picker; prepare for palettes.

**Start from:** copy or promote `stage1_picker3.html` (e.g. toward `index.html` when ready). Do **not** restart from picker / picker2.

Suggested work:

- Dual-pane shell: **picker column | main panel placeholder** (“Palettes coming soon”)
- Mobile: stack or tabs stub (`Picker` | `Palettes`)
- Optional polish: copy-on-click affordance, gamut hint, keyboard docs  
- Split into `index.html` + `js/` + `css/` only if size demands it  
- Keep dual-state / CHL lock semantics intact when modularizing  

---

### Stage 3 — Palette / harmony browser (OKLCH-native)

**Goal:** Right-hand (or tab) relationship explorer from anchors.

- **Seeds:** use `colorTools.getAnchors()` — 1 color (default) or 2–3 for multi-seed constructions  
- Families: monochromatic, analogous, complementary, split, triadic, tetradic, etc.  
- **Parameters:** spread, split angle, count, rotation; chroma/lightness policies in **OKLCH**  
- Visualizations: compact swatch strips + optional exploration matrices (OKLCH L/C)  
- Click swatch → copy; secondary → set as active anchor / base  
- Shading / temperature as family or sibling mode (v1 intent, better math)  
- Desktop: picker + browser side-by-side; mobile: tabs/sections  

(Details in §D.)

---

### Stage 4 — Visualizers

**Goal:** Validate palettes emotionally and structurally.

1. **Nebula / clouds + glowing orbs** — Three.js or Canvas; `prefers-reduced-motion`; not always-on if costly  
2. **Web UI theme sample** — roles: surfaces, text hierarchy, primary/secondary/accent, semantic success/warn/danger, etc., derived from seeds with contrast awareness  

---

### Stage 5 — Polish & product

- URL-shareable state  
- localStorage  
- Accessibility of the tool chrome  
- Export (CSS variables, JSON tokens)  
- Optional P3 / fallback swatches  
- Optional 3D OKLCH map (Three.js) as *secondary* view — not primary picker  

---

## C. Stage 1 technical snapshot (as built — `stage1_picker3.html`)

```
stage1_picker3.html
├── <style>  100dvh lock, flex wheel area, CQ square fit, compact controls
├── .card
│   ├── .wheel-area > canvas#wheelBase + canvas#wheelUI
│   ├── .anchors (×3 slots)
│   ├── .value-row (mode toggle + #valueInput)
│   └── .sliders (HSL group + CHL/OKLCH group)
└── <script type="module">
    ├── Culori: converter, formatHex, parse, clampChroma
    ├── state (HSL) + oklch buffer + authority
    ├── maxInGamutC(L,H) via clampChroma
    ├── setFromHsl / setOklchChannel / setOklchAll
    ├── dual-canvas draw (conic ring + S/L square + selectors)
    ├── anchors + window.colorTools
    └── ResizeObserver layout
```

**Do not regress:**

| Behavior | Rule |
|----------|------|
| CHL C slider | Mutates only `oklch.c`; H/L fixed |
| CHL H / L sliders | May soft-clamp **C** only if ceiling shrinks |
| C slider max | Dynamic in-gamut max for current L/H |
| Wheel / HSL | HSL authority; re-derive OKLCH for CHL display |
| Viewport | No page scroll during pick/adjust |

---

## D. Palette browser (future) — retained direction

### D.1 Why OKLCH helps here

- Equal ΔL steps look evenly bright across hues  
- Harmonies by **hue angle** behave more predictably  
- Theme ramps (light → dark primary) stay coherent  
- Contrast-related work pairs better with perceptual L  

### D.2 Anchors → palettes

| Anchors filled | Intent |
|----------------|--------|
| **1** | Classic single-seed harmonies / ramps from one base |
| **2** | Blend, contrast pairs, dual-brand, constrained interpolations |
| **3** | Triad seeds, richer multi-role themes |

Empty slots stay unused (not zero chroma). Active slot is what the picker writes.

### D.3 Families & parameters (summary)

| Family | Geometry knobs | Value knobs |
|--------|----------------|-------------|
| Monochromatic | — | L steps, C steps |
| Analogous | spread °, count | shared or stepped L/C |
| Complementary | ~180° (OKLCH hue) | balance / dominance |
| Split-complementary | split ° | … |
| Triadic / tetradic | rotation, rectangle separation | … |
| Shading / temperature | warm/cool shift | L contrast, C contrast |
| Multi-seed (2–3) | TBD: interpolate / lock roles | preserve seed CHL |

### D.4 Visualizations (later)

- Ready strips (3–6 colors)  
- Exploration matrices  
- Wheel arc markers on/near the ring  
- Feed into theme mock + nebula  

### D.5 Theme role starter set

`background`, `surface`, `surface-elevated`, `border`, `text-primary`, `text-secondary`, `text-muted`, `text-inverse`, `primary`, `on-primary`, `secondary`, `accent`, `success`, `warning`, `danger`, `info` (+ hovers later).

---

## E. What v1 taught us (intent only)

| Keep as intent | Leave behind |
|----------------|--------------|
| Precise pick + fine tune | React 16 CRA, cookies-as-state |
| Live relationship previews | Hard-coded HSL-only math as *core* |
| Promote swatch → base color | Half-finished Contrast UI as-is |
| Copyable outputs | Nested `color_tools/color_tools` structure |
| Hue ring + S/L square UX | Implementing palette math in HSL |

v1 wheel is HSL-shaped — **kept as interaction**. Palette math and CHL fine-tune are **OKLCH**. Early v2 polar disc prototype is archived in `stage1_picker.html` only.

---

## F. Research appendix (short)

### Color spaces

| Space | Role in v2 |
|-------|------------|
| OKLCH | **Primary** for CHL, export option, palette math |
| HSL | Wheel geometry + optional display |
| sRGB | Display / hex export / gamut test |

### References (inspiration, not UI to copy)

- [oklch.com](https://oklch.com/) — science & gamut holes  
- [Eric Portis — Okay, Color Spaces](https://ericportis.com/posts/2024/okay-color-spaces/) — cross-section mental model  
- [Bottosson — Okhsl/Okhsv pickers](https://bottosson.github.io/posts/colorpicker/) — cylindrical picker thinking  

### Libraries

| Lib | Notes |
|-----|--------|
| **Culori** | In use (CDN); OKLCH + `clampChroma` |
| Color.js | Capable; heavier — not needed yet |
| Hand-rolled | Possible later if offline-only is required |

### When to add Three.js

| Feature | Engine |
|---------|--------|
| Core picker | **Canvas 2D** (done) |
| Nebula / orbs | **Three.js** or 2D particles |
| Optional 3D gamut solid | **Three.js** |

---

## G. Open items (post–Stage 1)

- [ ] Promote `stage1_picker3.html` → app shell / `index.html` when Stage 2 starts  
- [ ] Persist anchors + active slot (localStorage / URL)  
- [ ] Multi-seed palette algorithms for 2–3 anchors  
- [ ] Whether to modularize JS before Stage 3  
- [ ] Optional: show soft “out of gamut” cue beyond C clamp  

---

## H. Session handoff checklist

When starting a **new** build chat:

1. Read this file — especially **§A**, **§B Stage 2**, and **§C do-not-regress**.  
2. **Open / extend `color_tools_v2/stage1_picker3.html` only** as the picker baseline.  
3. Do **not** rebuild from `stage1_picker.html` or `stage1_picker2.html` unless the user asks.  
4. Preserve CHL channel lock + dual authority + anchor model.  
5. Prefer Stage 2 shell + Stage 3 palette hooks next.  
6. No React, no Three.js for the core picker.

---

## I. North star (updated)

> **Color Tools v2** is a vanilla, OKLCH-first color workshop: a v1-style hue ring + S/L square for fast picking, OKLCH (CHL) for precise perceptually even control and palette math, multi-anchor seeds (1–3), then parameter-rich harmony browsing and visual validation (nebula + UI theme) — expanding cleanly from a single HTML file into a mobile-friendly / desktop-dense tool without framework baggage.

---

*End of plan. Stage 1 locked on `stage1_picker3.html`. Next session: Stage 2 shell and/or palette foundation.*
