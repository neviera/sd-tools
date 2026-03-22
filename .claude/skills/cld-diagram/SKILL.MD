---
name: cld-diagram
description: >
  Generates an interactive React causal loop diagram (CLD) from a System Dynamics JSON
  (produced by the sd-entity-extraction skill or any compatible SD JSON). Use this skill
  whenever the user wants to: visualize a system dynamics model, draw a causal loop diagram,
  inspect feedback loops, explore stocks and flows visually, render an SD model as a diagram,
  or see variable relationships as a graph. Trigger even if the user says "show me the model",
  "draw the loops", "visualize this JSON", "make a diagram of the variables", or "I want to
  see the causal structure". Always use this skill when SD JSON is present and any visual or
  diagrammatic output is requested.
---

# CLD Diagram Skill

Renders an interactive causal loop diagram as a **React component** from SD extraction JSON.

## Inputs

Accepts either:
1. **SD JSON file** — output from `sd-entity-extraction` skill (`sd_set_4` block used by default)
2. **Inline SD JSON** — pasted or described in conversation
3. **Minimal variable list** — if no JSON exists, prompt user for variables and links first

Always prefer `sd_set_4` (the reconciled, user-facing set). Fall back to `sd_set_3` if `sd_set_4`
is absent.

---

## Architecture

The React component has **three zones**:

```
┌─────────────────────────────────┬──────────────────┐
│                                 │                  │
│         DIAGRAM CANVAS          │  SIDEBAR         │
│   (D3 force + circular loops)   │  INSPECTOR       │
│                                 │  (selected node) │
│                                 │                  │
├─────────────────────────────────┴──────────────────┤
│  LOOP FILTER BAR    [R1] [B1] [B2] [B3] [B4] [ALL] │
└────────────────────────────────────────────────────┘
```

---

## Layout — Circular by Loop

### Algorithm
1. Identify all named loops from `loops[]` array
2. Assign each loop a **ring position** — loops are arranged as overlapping circles
3. Place each variable on the circumference of its **primary loop ring**
   - Primary loop = the loop with the highest confidence that contains this variable
   - Variables shared between loops sit at the intersection point of their rings
4. Variables not in any loop (parameters, constants, unilateral auxiliaries) form an
   **outer orbit** ring around the diagram
5. Apply a light force-simulation pass (D3) to resolve overlaps without destroying the
   circular intent

### Loop ring sizing
- Ring radius = `80 + (loop.variables.length * 15)` px
- Ring centers distributed evenly around the canvas center
- For ≤3 loops: triangular arrangement; 4–6 loops: hexagonal; >6: grid

---

## Visual Language

Read `references/visual-spec.md` for full token definitions. Summary:

| Element | Shape | Color |
|---|---|---|
| Stock | Rectangle (rounded) | `#4A90D9` blue |
| Flow | Diamond | `#E8A838` amber |
| Auxiliary | Circle | `#7DC47D` green |
| Parameter | Hexagon | `#9B8EC4` purple |
| Constant | Small circle (filled) | `#B0B0B0` grey |

**Links:**
- `+` polarity → solid line, arrowhead, green tint
- `−` polarity → dashed line, arrowhead, red tint
- `delay` = true → double-slash mark on the link midpoint (SD convention)
- Line weight scales with `confidence` (1.0 = 2.5px, 0.6 = 1px)

**Loop labels:**
- `R` loops → label in warm amber, clockwise arrow badge
- `B` loops → label in cool blue, counterclockwise arrow badge
- Hover loop label → highlight all variables and links in that loop

---

## Sidebar Inspector

Activated by clicking any **node** or **link**. Shows:

### Node panel
```
[TYPE BADGE]  Variable Name
─────────────────────────────
Unit:          people/year
Equation:      f(city_attractiveness, ...)
Confidence:    ████████░░  0.8
Loops:         B1, B3
Evidence:      "triggers out-migration of lower-income..."
⚠ Warning:    unilateral_low_confidence — found only in Pass 2
```

### Link panel
```
Population  ──(+)──►  Housing Demand
─────────────────────────────────────
Polarity:    +  (increases)
Delay:       No
Confidence:  ██████████  1.0
Loops:       R1, B2
Evidence:    "population growth face a compounding..."
```

---

## Interaction Model

| Action | Behaviour |
|---|---|
| Click node | Open sidebar, highlight all connected links |
| Click link | Open sidebar for link details |
| Click loop badge | Highlight all nodes/links in that loop; dim others |
| Click loop filter bar | Same as loop badge |
| Hover node | Show mini tooltip: name + type |
| Hover link | Show mini tooltip: from → to, polarity |
| Click canvas background | Deselect all, clear sidebar |
| Scroll / pinch | Zoom canvas |
| Drag node | Reposition node (sticky) |
| Double-click canvas | Reset layout |

---

## Loop Filter Bar

Renders one pill per loop at the bottom:
- **[ALL]** — default, shows everything
- **[R1], [B1]...** — isolate a single loop; dim all non-members to 15% opacity
- Active pill has filled background; inactive is outline only
- Pill color matches loop type (amber=R, blue=B)

---

## Confidence & Warning Indicators

- Nodes with `confidence < 0.8` get a dashed border
- Nodes with any warning get a small `⚠` badge (amber triangle) in top-right corner
- Clicking the badge opens the warning in the sidebar
- A **legend strip** at top-right of canvas shows: solid border = confirmed, dashed = unilateral,
  ⚠ = has warning

---

## Implementation Instructions

1. Use **D3.js** (available via CDN at `https://cdnjs.cloudflare.com/ajax/libs/d3/7.8.5/d3.min.js`)
   for force simulation and SVG rendering inside React
2. Use **React state** (`useState`, `useEffect`, `useRef`) — no external state libraries
3. Embed D3 inside a `useEffect` that runs when data changes; attach to a `ref` div
4. The component accepts a single `sdJson` prop (the full SD JSON object)
5. Parse `sd_set_4` (or `sd_set_3` fallback) to extract nodes and links
6. All data lives in component state — no `localStorage`

### Component signature
```jsx
export default function CLDDiagram({ sdJson }) { ... }
```

### Data transformation (before rendering)
```js
// From sd_set_4:
const nodes = sdJson.sd_set_4.variables.map(v => ({
  id: v.id,
  name: v.name,
  type: v.type,          // stock|flow|auxiliary|parameter|constant
  unit: v.unit,
  equation_hint: v.equation_hint,
  confidence: v.confidence,
  initial_value: v.initial_value,
  warning: warnings.find(w => w.element_id === v.id) || null,
  loops: loops.filter(l => l.variables.includes(v.id)).map(l => l.id)
}))

const links = sdJson.sd_set_4.links.map(l => ({
  source: l.from,
  target: l.to,
  polarity: l.polarity,
  delay: l.delay,
  confidence: l.confidence,
  loops: loops.filter(loop => 
    loop.variables.includes(l.from) && loop.variables.includes(l.to)
  ).map(loop => loop.id)
}))
```

### Label truncation by type
```js
// Stocks are wider (rect), so allow more chars than circles/diamonds
function truncate(name, type) {
  const limits = { stock: 14, flow: 11, auxiliary: 13, parameter: 13, constant: 8 }
  const n = limits[type] || 12
  return name.length > n ? name.slice(0, n - 1) + "…" : name
}
```

### Circular loop positioning (before force sim)
```js
// Pre-position nodes on loop rings
loops.forEach((loop, loopIndex) => {
  const angle = (2 * Math.PI * loopIndex) / loops.length
  const ringCx = centerX + ringSpread * Math.cos(angle)
  const ringCy = centerY + ringSpread * Math.sin(angle)
  const r = 80 + loop.variables.length * 15
  loop.variables.forEach((varId, i) => {
    const theta = (2 * Math.PI * i) / loop.variables.length
    node.x = ringCx + r * Math.cos(theta)
    node.y = ringCy + r * Math.sin(theta)
  })
})
// Then run d3 force with low alpha (0.1) to resolve overlaps only
```

### Outer orbit sizing (scales with model size)
```js
// Scale outer orbit radius so unlooped nodes stay close to the core.
// Base: 43% of canvas min-dimension, but shrink when many loop nodes
// already fill the centre — unlooped nodes should not exceed 55% of canvas.
const loopedCount = assigned.size
const totalCount = variables.length
const unloopedFraction = (totalCount - loopedCount) / totalCount
const outerR = Math.min(W, H) * (0.30 + unloopedFraction * 0.18)
// Result: small models (few loop vars) → tighter orbit (~0.38 * min)
//         large models (most vars in loops) → wider orbit (~0.48 * min)
```

### Delay tick placement on curved links
```js
// Ticks must sit ON the visible Bézier curve, not on the straight chord.
// Evaluate the quadratic Bézier at t=0.5 for the true visual midpoint:
function bezierMid(x1, y1, mx, my, x2, y2) {
  // t=0.5 on Q x1,y1 mx,my x2,y2
  return {
    x: 0.25*x1 + 0.5*mx + 0.25*x2,
    y: 0.25*y1 + 0.5*my + 0.25*y2,
    // tangent direction at t=0.5 for tick perpendicular
    tx: (mx - x1) * 0.5 + (x2 - mx) * 0.5,
    ty: (my - y1) * 0.5 + (y2 - my) * 0.5
  }
}
// Use bm.tx / bm.ty (normalised) for the tangent angle, then rotate 90°
// to get the perpendicular direction for the tick lines.
```

---

## Output

Produce a **single self-contained `.jsx` file** that:
- Imports React hooks and D3 from CDN/imports
- Contains the full `CLDDiagram` component
- Includes hardcoded demo data (the housing policy SD JSON) as a default prop
  so it renders immediately without needing an external data source
- Is ready to drop into any React environment or Claude artifact

See `references/visual-spec.md` for full color tokens, font choices, and animation specs.