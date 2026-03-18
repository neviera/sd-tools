---
name: sd-entity-extraction
description: >
  Extracts System Dynamics (SD) entities from policy documents, interview transcripts, and
  general descriptive text, producing simulation-ready JSON output. Use this skill whenever
  the user wants to: build a system dynamics model from text, extract stocks/flows/auxiliaries
  from a document, identify feedback loops in a report, convert text into a causal loop diagram,
  prepare variables for a Python SD simulation, or analyze causal structure in policy or interview
  content. Trigger even if the user only mentions "causal variables", "feedback", "system model",
  "simulation from text", or "what are the key variables in this document".
---

# SD Entity Extraction Skill

Converts unstructured text (policy reports, interview transcripts, general prose) into a
simulation-ready System Dynamics JSON structure, using a four-pass pipeline that cross-validates
two independent extraction strategies.

## Pipeline Overview

```
Source Text
    │
    ├──[Pass 1]──► SD Set 1  (direct SD extraction)
    │
    ├──[Pass 2]──► ENT Set   (theory-neutral entity + causality extraction)
    │                │
    └──[Pass 3]──────► SD Set 2  (SD classification of ENT Set)
                           │
              [Pass 4] Compare SD Set 1 vs SD Set 2
                           │
                    ┌──────┴──────┐
                  SD Set 3      SD Set 4
               (reconciled)   (presented to user)
```

---

## Pass 1 — Direct SD Extraction → SD Set 1

Extract SD entities using domain knowledge of system dynamics terminology.

**Prompt framing:**
> "Read the following text as a system dynamics modeler. Identify all stocks, flows, auxiliary
> variables, parameters, and feedback loops. For each element, note supporting evidence from
> the text."

**Extract for each variable:**
- `id`: unique slug (snake_case)
- `name`: human-readable label
- `type`: one of `stock | flow | auxiliary | parameter | constant`
- `description`: what it represents in the system
- `unit`: inferred unit (e.g. "people", "USD/year", "dimensionless") — mark as `"inferred"` or `"unknown"` if uncertain
- `initial_value`: numeric estimate or `null` — include reasoning if estimated
- `polarity_in`: list of incoming links with polarity `+` or `−`
- `evidence`: verbatim short quote (<15 words) or paraphrase from source text

**Extract for each link:**
- `from`: source variable id
- `to`: target variable id
- `polarity`: `+` or `−`
- `delay`: `true/false` — whether a time delay is implied
- `evidence`: brief text reference

**Extract for each loop:**
- `id`: e.g. `R1`, `B1`
- `type`: `reinforcing` or `balancing`
- `variables`: ordered list of variable ids in the loop
- `description`: plain-language description of loop behavior

---

## Pass 2 — Theory-Neutral Entity Extraction → ENT Set

Extract without applying SD terminology. This pass is intentionally agnostic — it captures
causal language as written, not as modeled.

**Prompt framing:**
> "Read the following text and identify all concepts, quantities, or conditions that change over
> time or influence other things. Do NOT use system dynamics terms. Extract causal relationships
> as stated or implied in the text."

**Extract for each entity:**
- `id`: unique slug
- `name`: noun phrase as close to source text as possible
- `description`: what it is
- `changes_over_time`: `true/false/unknown`
- `measurable`: `true/false/unknown`
- `evidence`: text reference

**Extract for each causal relation:**
- `cause`: entity id
- `effect`: entity id
- `direction`: `increases | decreases | unknown`
- `strength`: `strong | moderate | weak | unknown`
- `conditional`: any stated conditions (or `null`)
- `evidence`: text reference

---

## Pass 3 — ENT Set → SD Classification → SD Set 2

Map each ENT Set entity to an SD type using the classification rules below.

**Classification rules (apply in order):**

| Condition | SD Type |
|---|---|
| Entity accumulates/depletes over time; has memory | `stock` |
| Entity is a rate of change of a stock; expressed per unit time | `flow` |
| Entity mediates between stocks/flows; computed from others | `auxiliary` |
| Entity is externally set; does not depend on system state | `parameter` |
| Entity is fixed; does not change during simulation | `constant` |

**For each mapped entity, also infer:**
- `unit`: based on entity type and context
- `initial_value`: numeric estimate or `null`
- `equation_hint`: natural-language description of how it might be computed (e.g., "proportional to stock A minus stock B")

**Rebuild links and loops** from ENT Set causal relations, now using SD variable ids.

---

## Pass 4 — Comparison, Reconciliation, and Delivery

### Step 4a — Compare SD Set 1 vs SD Set 2

For each variable and link, check for agreement or conflict:

| Agreement type | Action |
|---|---|
| Both sets agree on type, links, polarity | Mark as `confirmed` |
| One set has it, the other doesn't | Mark as `unilateral` — note which pass found it |
| Both have it but disagree on type | Mark as `conflict_type` |
| Both have it but disagree on polarity | Mark as `conflict_polarity` |
| Both have it but disagree on loop membership | Mark as `conflict_loop` |

### Step 4b — Build SD Set 3 (Reconciled)

Resolution rules:
- `confirmed` → include as-is
- `unilateral` → include with lower `confidence` score (0.6 vs 1.0)
- `conflict_type` → apply classification rules from Pass 3; prefer `stock` > `flow` > `auxiliary` > `parameter` when ambiguous; note both options in `alternatives`
- `conflict_polarity` → default to `unknown`; add both options to `alternatives`
- `conflict_loop` → include loop but mark as `tentative: true`

### Step 4c — Deliver SD Set 4 (User-Facing)

Present all four sets in a single JSON response. See output schema in `references/output-schema.md`.

---

## Output Instructions

1. Always produce the full four-set JSON structure (see `references/output-schema.md`)
2. After the JSON, append a brief **Model Summary** in prose:
   - Total confirmed vs unilateral vs conflicting elements
   - Key feedback loops identified
   - Suggested next steps for the simulation developer
3. Flag any sections of source text that were ambiguous or likely contain additional variables not captured

---

## Python Integration

The enhanced output schema includes PySD/BPTK-Py integration hints. See `references/output-schema.md` for:
- Library-specific import examples with `load` patterns
- Run structure examples with `run` commands
- Data validation checklists for simulation setup
- Best practices for variable ordering

### Quick Integration Pattern

```python
# Load and run the extracted model
import pysd
model = pysd.read_model("extracted_model.py")
results = model.run()

# For BPTK-Py, use the integration hints from the schema
# See references/output-schema.md for specific library examples
```

---

## Time Horizon & Simulation Metadata

At the top level of the JSON, include a `simulation_metadata` block:
- `time_unit`: inferred from text (e.g. "years", "months", "weeks") — default `"years"`
- `suggested_time_horizon`: numeric estimate based on the dynamics described
- `suggested_dt`: recommended integration timestep (default: `time_horizon / 100`)
- `integration_method`: default `"euler"` unless text implies stiff dynamics (then `"rk4"`)
- `domain`: inferred domain tag (e.g. "public_health", "economics", "ecology", "policy")
- `source_type`: `"policy_document" | "interview_transcript" | "general_text" | "mixed"`

---

## Enhanced Schema Usage

### Verification Status Tracking

Every variable must have a `verification_status` field:

| Status | Meaning | Use Case |
|--------|---------|----------|
| `complete` | Fully captured with evidence | High-confidence variables from text |
| `partial` | Inferred or weak evidence | Variables from context/clues |
| `inferred` | Created from patterns | Variables derived from common patterns |
| `estimated` | Guessed from context | Variables with insufficient evidence |

### Dependencies Tracking

Each variable with computation (flows, auxiliaries) needs `dependencies`:

- `required_for`: Equations that depend on this variable
  - Example: `population_growth` requires `birth_rate`, `death_rate`
- `upstream`: Variables this variable depends on
  - Example: `birth_rate` requires `population`, `fertility_rate`

### Causal Strength

Links include causal strength for simulation tuning:

- `strong`: Direct, explicit relationships
- `moderate`: Inferred or conditional relationships
- `weak`: Indirect or potential relationships
- `unknown`: Unclear relationship strength

---

## Best Practices

1. **Always include `verification_status`** for every variable - prevents downstream processing issues
2. **Use `dependencies` to track upstream relationships** for all flows and auxiliaries
3. **Mark `tentative: true` on uncertain loops** to reduce simulation noise
4. **Use severity-based warnings** for implementation guidance
5. **Set `found_in` array** to track which sd_sets discovered each element
6. **Include `initial_value_reasoning`** when `initial_value` is estimated or `null`
7. **Use `temporal_order`** (before/after) to model time delays explicitly
8. **Document `code_impact`** in warnings for actionable guidance

---

## Validation Gates

Before final output:

- [ ] All `verification_status` fields are populated for variables
- [ ] All `dependencies` objects are complete (required_for + upstream) for flows and auxiliaries
- [ ] All `tentative` loops are explicitly documented with rationale
- [ ] Warnings with `severity: critical` are resolved or explained
- [ ] Extensibility tags (`simulation_ready`, `diagram_ready`, etc.) are set appropriately
- [ ] All `evidence` fields reference actual text content
- [ ] All `initial_value` fields include reasoning when `null`

---

## Quality Checks

Before finalising output, verify:
- [ ] Every variable has `verification_status` field populated
- [ ] Every flow has `dependencies.required_for` (for equations that need it)
- [ ] Every auxiliary has `dependencies` object with `upstream` variables
- [ ] Every link has `temporal_order` (before/after)
- [ ] Every loop has `topology` object (strength, sign_pattern, path_length)
- [ ] Warnings are categorized by severity (critical/high/medium/low)
- [ ] Extensibility tags are set appropriately (simulation_ready, diagram_ready, etc.)
- [ ] All polarities are specified or explicitly marked `unknown`
- [ ] `initial_value` fields include reasoning when estimated
- [ ] All `evidence` fields reference actual text content
- [ ] Every flow is connected to at least one stock
- [ ] Every loop contains at least one stock
- [ ] No variable has zero connections

---

## Examples

### Reconciling Variable Conflicts

When `conflict_type` occurs in SD Set 3:

1. **Prefer `stock` if entity "accumulates/depletes"**
   - Evidence: "population continues to grow each year"
   - Type: `stock`
   - Status: `confirmed`

2. **Prefer `flow` if entity is "rate per unit time"**
   - Evidence: "birth rate is 2 people per year"
   - Type: `flow`
   - Status: `confirmed`

3. **Store alternatives for user decision**
   ```json
   {
     "id": "population_growth_rate",
     "type": "auxiliary",
     "alternatives": [
       {"type": "stock", "confidence": 0.7, "reasoning": "Could be cumulative"},
       {"type": "flow", "confidence": 0.8, "reasoning": "Expressed as rate"}
     ]
   }
   ```

### Handling Missing Initial Values

When `initial_value` is `null`:

1. **Set `verification_status` to inferred/estimated**
2. **Include `initial_value_reasoning`**
3. **Mark `dependencies.required_for`**

```json
{
  "id": "birth_rate",
  "type": "flow",
  "initial_value": null,
  "initial_value_reasoning": "Birth rate requires fertility_fraction data not present in source text",
  "verification_status": "inferred",
  "dependencies": {
    "required_for": ["population_growth"],
    "upstream": ["population", "fertility_fraction"]
  }
}
```

### Documenting Tentative Loops

When loop confidence is uncertain:

```json
{
  "id": "B2",
  "type": "balancing",
  "tentative": true,
  "description": "Decreases when unemployment rises, increases when it falls",
  "evidence": "Stated relationship between unemployment and social spending",
  "topology": {
    "strength": "weak",
    "sign_pattern": "negative",
    "path_length": 4
  }
}
```

---

## Reference Files

- `references/output-schema.md` — Full JSON schema with annotated examples, including:
  - Enhanced verification_status tracking
  - Dependencies and upstream relationships
  - Loop topology and causal strength
  - Severity-based warnings
  - Error/Warning Registry
  - Extensibility Tags
  - Python integration hints for PySD/BPTK-Py
  - Summary of Schema Enhancements
- `references/sd-classification-guide.md` — Detailed stock/flow/auxiliary classification heuristics with examples
- `references/benchmark-datasets.md` — Known SD benchmark datasets for evaluation
- `references/validation-guidelines.md` — Guidance for new schema fields (verification_status, dependencies)

Read these reference files when you need schema details or classification edge cases.