# sd-entity-extraction

A Claude Code skill for extracting System Dynamics entities from policy documents, interview transcripts, and descriptive text.

## Overview

This skill transforms natural language descriptions of systems into structured System Dynamics (SD) model snapshots. It identifies:

- **Stocks**: Accumulating quantities with memory (e.g., population, pollution)
- **Flows**: Rates of change (e.g., birth rate, immigration)
- **Auxiliary Variables**: Computed intermediate values (e.g., unemployment rate)
- **Parameters**: Fixed external values (e.g., tax rates)
- **Feedback Loops**: Reinforcing and balancing loops in the system

## Output

The skill produces a JSON file containing:
- Raw entity extraction (sd_set_1)
- Causal relations (ent_set)
- Classified entities with SD types (sd_set_2)
- Reconciled feedback loops (sd_set_3)
- Final simulation-ready model (sd_set_4)

The JSON serves as a **system snapshot** for consumption by downstream skills (e.g., code generation, simulation, visualization).

## Usage

```
/sd-entity-extraction <text>
```

Or use the skill when working with policy documents, interviews, or any text describing dynamic systems.

## Files

- `SKILL.md` - Skill definition and prompt
- `references/sd-classification-guide.md` - Classification rules for stocks, flows, auxiliaries
- `references/output-schema.md` - JSON output structure
- `references/benchmark-datasets.md` - Evaluation datasets for testing

## Schema Version

Current version: 1.0

For questions or issues, please refer to the output schema documentation.