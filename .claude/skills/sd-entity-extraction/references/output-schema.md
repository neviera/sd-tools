# Output Schema Reference

## Top-Level Structure

```json
{
  "simulation_metadata": { ... },
  "sd_set_1": { ... },
  "ent_set": { ... },
  "sd_set_2": { ... },
  "sd_set_3": { ... },
  "sd_set_4": { ... }
}
```

---

## simulation_metadata

```json
{
  "simulation_metadata": {
    "time_unit": "years",
    "suggested_time_horizon": 20,
    "suggested_dt": 0.25,
    "integration_method": "euler",
    "domain": "public_health",
    "source_type": "policy_document",
    "source_description": "Brief description of the source text",
    "extraction_date": "ISO-8601 date",
    "notes": "Any important caveats about the extraction"
  }
}
```

---

## sd_set_1 / sd_set_2 — Direct and Classified SD Extractions

Both sets share the same schema:

```json
{
  "sd_set_1": {
    "variables": [
      {
        "id": "population",
        "name": "Population",
        "type": "stock",
        "description": "Total number of people in the system",
        "unit": "people",
        "unit_confidence": "inferred",
        "initial_value": 1000000,
        "initial_value_reasoning": "Estimated from text reference to 'approximately one million residents'",
        "equation_hint": "INTEG(birth_rate - death_rate, initial_population)",
        "evidence": "the region supports roughly one million people"
      },
      {
        "id": "birth_rate",
        "name": "Birth Rate",
        "type": "flow",
        "description": "Rate at which new people enter the population",
        "unit": "people/year",
        "unit_confidence": "inferred",
        "initial_value": null,
        "initial_value_reasoning": null,
        "equation_hint": "population * fertility_fraction",
        "evidence": "birth rates have remained stable at around 2%"
      },
      {
        "id": "fertility_fraction",
        "name": "Fertility Fraction",
        "type": "parameter",
        "description": "Fraction of population that gives birth per year",
        "unit": "1/year",
        "unit_confidence": "inferred",
        "initial_value": 0.02,
        "initial_value_reasoning": "Directly stated in text as '2%'",
        "equation_hint": "constant = 0.02",
        "evidence": "birth rates have remained stable at around 2%"
      }
    ],
    "links": [
      {
        "from": "population",
        "to": "birth_rate",
        "polarity": "+",
        "delay": false,
        "evidence": "larger population produces more births"
      },
      {
        "from": "birth_rate",
        "to": "population",
        "polarity": "+",
        "delay": false,
        "evidence": "births add to the population stock"
      }
    ],
    "loops": [
      {
        "id": "R1",
        "type": "reinforcing",
        "variables": ["population", "birth_rate", "population"],
        "description": "Larger population generates more births, which further grows the population",
        "tentative": false
      }
    ]
  }
}
```

---

## ent_set — Theory-Neutral Entities

```json
{
  "ent_set": {
    "entities": [
      {
        "id": "number_of_residents",
        "name": "number of residents",
        "description": "The count of people living in the region",
        "changes_over_time": true,
        "measurable": true,
        "evidence": "the region supports roughly one million people"
      },
      {
        "id": "new_arrivals_per_year",
        "name": "new arrivals per year",
        "description": "How many people move into the region annually",
        "changes_over_time": true,
        "measurable": true,
        "evidence": "annual in-migration has been increasing"
      }
    ],
    "causal_relations": [
      {
        "cause": "new_arrivals_per_year",
        "effect": "number_of_residents",
        "direction": "increases",
        "strength": "strong",
        "conditional": null,
        "evidence": "as more people arrive, the population grows"
      }
    ]
  }
}
```

---

## sd_set_3 — Reconciled (Merged) Set

Adds `status`, `confidence`, and `alternatives` fields to each element:

```json
{
  "sd_set_3": {
    "variables": [
      {
        "id": "population",
        "name": "Population",
        "type": "stock",
        "status": "confirmed",
        "confidence": 1.0,
        "alternatives": [],
        "description": "Total number of people in the system",
        "unit": "people",
        "unit_confidence": "inferred",
        "initial_value": 1000000,
        "initial_value_reasoning": "Estimated from text",
        "equation_hint": "INTEG(birth_rate - death_rate, initial_population)",
        "found_in": ["sd_set_1", "sd_set_2"]
      },
      {
        "id": "service_quality",
        "name": "Service Quality",
        "type": "auxiliary",
        "status": "conflict_type",
        "confidence": 0.7,
        "alternatives": [
          {"type": "stock", "source": "sd_set_1", "reasoning": "may accumulate over time"},
          {"type": "auxiliary", "source": "sd_set_2", "reasoning": "computed from capacity and demand"}
        ],
        "description": "Perceived quality of public services",
        "unit": "dimensionless",
        "unit_confidence": "inferred",
        "initial_value": null,
        "initial_value_reasoning": null,
        "equation_hint": "service_capacity / population",
        "found_in": ["sd_set_1", "sd_set_2"]
      },
      {
        "id": "informal_sector_employment",
        "name": "Informal Sector Employment",
        "type": "stock",
        "status": "unilateral",
        "confidence": 0.6,
        "alternatives": [],
        "description": "Number of people employed in informal sector",
        "unit": "people",
        "unit_confidence": "unknown",
        "initial_value": null,
        "initial_value_reasoning": null,
        "equation_hint": null,
        "found_in": ["sd_set_2"]
      }
    ],
    "links": [
      {
        "from": "population",
        "to": "birth_rate",
        "polarity": "+",
        "status": "confirmed",
        "confidence": 1.0,
        "delay": false,
        "alternatives": []
      },
      {
        "from": "crowding",
        "to": "migration_rate",
        "polarity": "unknown",
        "status": "conflict_polarity",
        "confidence": 0.5,
        "delay": false,
        "alternatives": [
          {"polarity": "+", "source": "sd_set_1", "reasoning": "crowding drives out-migration"},
          {"polarity": "-", "source": "sd_set_2", "reasoning": "text ambiguous"}
        ]
      }
    ],
    "loops": [
      {
        "id": "R1",
        "type": "reinforcing",
        "variables": ["population", "birth_rate", "population"],
        "description": "Population growth reinforcing loop",
        "status": "confirmed",
        "tentative": false,
        "found_in": ["sd_set_1", "sd_set_2"]
      }
    ]
  }
}
```

---

## sd_set_4 — Final Deliverable (Clean, User-Facing)

SD Set 4 is a filtered version of SD Set 3. It includes:
- All `confirmed` elements (confidence 1.0)
- All `unilateral` elements with confidence ≥ 0.6
- `conflict_*` elements with the reconciled best-guess type/polarity filled in
- Conflicts surfaced as human-readable warnings

```json
{
  "sd_set_4": {
    "ready_for_simulation": true,
    "warnings": [
      {
        "element_id": "service_quality",
        "warning_type": "type_conflict",
        "message": "service_quality was classified as 'auxiliary' (reconciled from conflict). Review before coding equations.",
        "alternatives": ["stock", "auxiliary"]
      },
      {
        "element_id": "crowding -> migration_rate",
        "warning_type": "polarity_conflict",
        "message": "Link polarity could not be resolved. Set to 'unknown'. Manual review required.",
        "alternatives": ["+", "-"]
      }
    ],
    "variables": [ ... ],
    "links": [ ... ],
    "loops": [ ... ],
    "python_hints": {
      "recommended_library": "PySD or BPTK-Py",
      "stock_template": "state[t+dt]['VAR'] = state[t]['VAR'] + (inflow - outflow) * dt",
      "suggested_file_structure": [
        "model.py       — stock/flow equations",
        "parameters.py  — constants and initial values",
        "simulate.py    — run loop and output",
        "visualize.py   — plot results"
      ]
    }
  }
}
```

---

## Confidence Score Reference

| Score | Meaning |
|---|---|
| 1.0 | Confirmed by both SD Set 1 and SD Set 2 |
| 0.8 | Strong unilateral — clear evidence in text |
| 0.6 | Weak unilateral — implied but not explicit |
| 0.5 | Conflict unresolved — requires user review |