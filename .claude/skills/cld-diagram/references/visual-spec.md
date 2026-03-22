# CLD Diagram Visual Specification

## Aesthetic Direction

**Industrial Blueprint** — dark canvas, precise geometric nodes, technical annotation
typography. Feels like a system engineer's schematic, not a slide deck.

---

## Color Tokens

```css
--bg-canvas:        #0F1117   /* near-black canvas */
--bg-sidebar:       #161B27   /* slightly lighter panel */
--bg-card:          #1E2535   /* node/card background */
--border-subtle:    #2A3348   /* default borders */
--border-active:    #4A90D9   /* selected / hover borders */

/* Node type colors */
--color-stock:      #4A90D9   /* blue */
--color-flow:       #E8A838   /* amber */
--color-auxiliary:  #7DC47D   /* green */
--color-parameter:  #9B8EC4   /* purple */
--color-constant:   #6B7280   /* grey */

/* Link polarity */
--color-positive:   #5DB87A   /* green link */
--color-negative:   #E05C5C   /* red link */
--color-unknown:    #8896A8   /* grey link */

/* Loop type colors */
--color-loop-R:     #E8A838   /* reinforcing = amber */
--color-loop-B:     #4A90D9   /* balancing = blue */

/* Text */
--text-primary:     #E8EDF4
--text-secondary:   #8896A8
--text-accent:      #4A90D9

/* Warning */
--color-warning:    #F59E0B
--color-conflict:   #EF4444
```

---

## Typography

```css
/* Display / node labels */
font-family: 'JetBrains Mono', 'Fira Code', monospace;
font-size: 11px;
font-weight: 500;
letter-spacing: 0.03em;

/* Sidebar body text */
font-family: 'IBM Plex Sans', sans-serif;
font-size: 13px;
line-height: 1.5;

/* Loop badges */
font-family: 'JetBrains Mono', monospace;
font-size: 10px;
font-weight: 700;
letter-spacing: 0.08em;
text-transform: uppercase;
```

Load via Google Fonts CDN:
```html
https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=IBM+Plex+Sans:wght@400;500&display=swap
```

---

## Node Shapes (SVG)

### Stock — Rounded Rectangle
```svg
<rect rx="4" ry="4" width="120" height="36"
  fill="var(--bg-card)" stroke="var(--color-stock)" stroke-width="2"/>
```

### Flow — Diamond
```svg
<!-- Diamond via rotated rect or polygon -->
<polygon points="0,-22 35,0 0,22 -35,0"
  fill="var(--bg-card)" stroke="var(--color-flow)" stroke-width="2"/>
```

### Auxiliary — Circle
```svg
<circle r="22"
  fill="var(--bg-card)" stroke="var(--color-auxiliary)" stroke-width="2"/>
```

### Parameter — Hexagon
```svg
<!-- Regular hexagon, r=22 -->
<polygon points="22,0 11,19 -11,19 -22,0 -11,-19 11,-19"
  fill="var(--bg-card)" stroke="var(--color-parameter)" stroke-width="2"/>
```

### Constant — Small filled circle
```svg
<circle r="12"
  fill="var(--color-constant)" stroke="none"/>
```

---

## Link Rendering

### Arrow marker (D3 SVG defs)
```svg
<defs>
  <marker id="arrow-pos" markerWidth="8" markerHeight="8"
          refX="6" refY="3" orient="auto">
    <path d="M0,0 L0,6 L8,3 z" fill="var(--color-positive)"/>
  </marker>
  <marker id="arrow-neg" ...fill="var(--color-negative)"/>
  <marker id="arrow-unk" ...fill="var(--color-unknown)"/>
</defs>
```

### Delay indicator
Draw two short parallel lines perpendicular to the link midpoint:
```js
// At midpoint of link, draw two tick marks
const mid = { x: (src.x + tgt.x) / 2, y: (src.y + tgt.y) / 2 }
const angle = Math.atan2(tgt.y - src.y, tgt.x - src.x)
const perp = angle + Math.PI / 2
// tick 1: offset -4px along link, perpendicular span ±6px
// tick 2: offset +4px along link, perpendicular span ±6px
```

### Polarity label (+/−)
Render `+` or `−` as a small text label 12px above the link midpoint, colored by polarity.

### Confidence → line weight
```js
strokeWidth: 0.5 + (link.confidence * 2.0)
// confidence 1.0 → 2.5px
// confidence 0.6 → 1.7px
// confidence 0.5 → 1.5px
```

### Dashed links (unilateral / low confidence)
```js
strokeDasharray: link.confidence < 0.8 ? "4 3" : "none"
```

---

## Node States

| State | Visual |
|---|---|
| Default | Solid border, `--bg-card` fill |
| Hover | Border brightens, slight scale(1.05), cursor pointer |
| Selected | Border = `--border-active`, box-shadow glow |
| In active loop | Full opacity |
| Not in active loop | Opacity 0.15 |
| Has warning | Amber `⚠` badge top-right, 14px |
| Unilateral (conf < 0.8) | Dashed border |
| Conflict | Red `!` badge, `--color-conflict` dashed border |

---

## Sidebar Layout

```
┌──────────────────────────────┐
│ [TYPE BADGE]  Variable Name  │  ← 16px bold, primary text
│ ─────────────────────────── │
│ ID:        variable_id       │  ← 11px mono, secondary
│ Unit:      people/year       │
│ Confidence: ████████░░ 0.8  │  ← custom bar, amber if <0.8
│ ─────────────────────────── │
│ EQUATION                     │  ← section header, 10px caps
│ f(city_attractiveness, ...)  │  ← 12px mono, code block bg
│ ─────────────────────────── │
│ LOOPS                        │
│ [B1] [B3]                    │  ← clickable loop pills
│ ─────────────────────────── │
│ EVIDENCE                     │
│ "triggers out-migration..."  │  ← italic, border-left accent
│ ─────────────────────────── │
│ ⚠ WARNING                   │  ← amber, only if present
│ unilateral_low_confidence    │
│ Found only in Pass 2...      │
└──────────────────────────────┘
```

Sidebar width: 280px, fixed right
Canvas: full width minus sidebar
Sidebar background: `--bg-sidebar` with left border `--border-subtle`

---

## Animations

```css
/* Node enter */
@keyframes nodeEnter {
  from { opacity: 0; transform: scale(0.6); }
  to   { opacity: 1; transform: scale(1); }
}
.node { animation: nodeEnter 0.3s ease-out; }

/* Sidebar slide in */
@keyframes sidebarIn {
  from { transform: translateX(20px); opacity: 0; }
  to   { transform: translateX(0); opacity: 1; }
}

/* Loop highlight transition */
.node, .link { transition: opacity 0.25s ease, stroke-width 0.2s ease; }
```

---

## Canvas Controls (top-right overlay)

Small icon buttons, 32×32px, `--bg-card` background:
- 🔍+ Zoom in
- 🔍− Zoom out  
- ⌂  Reset layout
- ⬚  Fit to screen

---

## Known Issues & Fixes (from test run v1)

Three issues were identified testing the skill on a fresh SIR epidemic model.
All are addressed in the implementation guidance above.

### Fix 1 — Label truncation by node type
**Problem:** Non-stock nodes (circles, diamonds, hexagons) were capped at 10–11
characters, causing names like "Transmission Prob" to truncate unnecessarily.
The housing model's shorter names masked this.

**Fix:** Use type-aware truncation limits (see Implementation Instructions).
Stocks get 14 chars (wider rect), flows/auxiliaries/parameters get 13.

### Fix 2 — Delay tick alignment on curved links
**Problem:** Delay tick marks used the straight-line chord angle between source
and target nodes, but links are rendered as quadratic Bézier curves. On long
curved links the ticks appeared visibly off the rendered path.

**Fix:** Evaluate the Bézier at `t=0.5` to find the true visual midpoint and
tangent direction (see `bezierMid()` helper in Implementation Instructions).
Use the tangent direction — not the chord angle — to orient the perpendicular ticks.

### Fix 3 — Outer orbit radius too large on small models
**Problem:** The outer orbit radius was a fixed fraction of canvas size
(`0.43 * min(W, H)`). On models with few looped variables (e.g. SIR has only
7 in loops out of 12 total), unlooped parameters landed far from the core,
requiring a zoom-out to see the full diagram.

**Fix:** Scale the outer orbit based on the fraction of variables that are
unlooped (see `outerR` formula in Implementation Instructions). Small models
with many unlooped nodes get a tighter orbit; large well-connected models
expand naturally.