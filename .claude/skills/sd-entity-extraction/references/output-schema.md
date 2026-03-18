# Output Schema Reference

## Schema Version

```json
{
  "schema_version": "1.0",
  "supported_types": {
    "stock": "Accumulating quantity with memory (e.g., population, pollution)",
    "flow": "Rate of change per time unit (e.g., birth_rate, immigration)",
    "auxiliary": "Computed intermediate variable (e.g., unemployment_rate)",
    "parameter": "Fixed external value (e.g., tax_rate)",
    "constant": "True constant that never changes"
  },
  "allowed_polarities": ["+", "-", "unknown"],
  "allowed_loop_types": ["reinforcing", "balancing"]
}
```

---

## Top-Level Structure

```json
{
  "schema_version": "1.0",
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

Add enhanced metadata:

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
    "notes": "Any important caveats about the extraction",
    "processing": {
      "toolchain": {
        "name": "sd-entity-extraction",
        "version": "1.0.0"
      },
      "pipeline_stages": ["Pass1", "Pass2", "Pass3", "Reconciliation"],
      "timestamp": "ISO-8601 timestamp"
    },
    "input": {
      "document_hash": "sha256:abc123...",
      "document_length": 2500,
      "document_type": "policy_document",
      "language": "en"
    }
  }
}
```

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

## Unit Schema

For downstream dimensional analysis:

```json
{
  "unit_schema": {
    "patterns": {
      "stock": ["people", "kg", "USD", "dimensionless"],
      "flow": ["people/year", "kg/day", "USD/month"],
      "auxiliary": ["dimensionless", "ratio"],
      "parameter": ["1/year", "dimensionless", "USD"]
    },
    "conventions": {
      "time": ["year", "month", "day", "hour"],
      "spatial": ["km", "m", "km²"]
    },
    "handling": {
      "missing": "Use 'unknown' with note in evidence field",
      "inconsistent": "Flag as warning, preserve original",
      "conversion_needed": "Add conversion factor to parameters"
    }
  }
}
```

---

## Verification Status Tags

Add to variables for model maturity tracking:

```json
{
  "verification_status": ["complete", "partial", "inferred", "estimated"]
}
```

---

## Dependencies/Upstream References

For computational ordering and data flow:

```json
{
  "dependencies": {
    "population": {
      "required_for": ["birth_rate", "death_rate", "service_quality"],
      "upstream": []
    },
    "birth_rate": {
      "required_for": ["population_growth"],
      "upstream": ["population", "fertility_rate"]
    }
  }
}
```

---

## Causality/Temporal Context

Enhance causal relations with temporal and conditional information:

```json
{
  "causal_relations": [
    {
      "cause": "new_arrivals_per_year",
      "effect": "number_of_residents",
      "direction": "increases",
      "temporal_order": "before",
      "conditional": null,
      "delay": "immediate",
      "strength": "strong",
      "evidence": "as more people arrive, the population grows"
    }
  ]
}
```

---

## sd_set_1 / sd_set_2 — Direct and Classified SD Extractions

Both sets share the same enhanced schema:

```json
{
  "sd_set_1": {
    "variables": [
      {
        "id": "population",
        "name": "Population",
        "type": "stock",
        "verification_status": "complete",
        "description": "Total number of people in the system",
        "unit": "people",
        "unit_confidence": "inferred",
        "initial_value": 1000000,
        "initial_value_reasoning": "Estimated from text reference to 'approximately one million residents'",
        "equation_hint": "INTEG(birth_rate - death_rate, initial_population)",
        "found_in": ["sd_set_1", "sd_set_2"],
        "dependencies": [],
        "evidence": "the region supports roughly one million people"
      },
      {
        "id": "birth_rate",
        "name": "Birth Rate",
        "type": "flow",
        "verification_status": "complete",
        "description": "Rate at which new people enter the population",
        "unit": "people/year",
        "unit_confidence": "inferred",
        "initial_value": null,
        "initial_value_reasoning": null,
        "equation_hint": "population * fertility_fraction",
        "found_in": ["sd_set_1", "sd_set_2"],
        "dependencies": {
          "required_for": ["population_growth"],
          "upstream": ["population", "fertility_fraction"]
        },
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
        "temporal_order": "before",
        "causal_strength": "strong",
        "evidence": "larger population produces more births"
      },
      {
        "from": "birth_rate",
        "to": "population",
        "polarity": "+",
        "delay": false,
        "temporal_order": "after",
        "causal_strength": "strong",
        "evidence": "births add to the population stock"
      }
    ],
    "loops": [
      {
        "id": "R1",
        "type": "reinforcing",
        "variables": ["population", "birth_rate", "population"],
        "description": "Larger population generates more births, which further grows the population",
        "tentative": false,
        "topology": {
          "nodes": ["population", "birth_rate"],
          "strength": "positive_feedback",
          "sign_pattern": ["+", "+"],
          "path_length": 3
        }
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
        "alternatives": ["stock", "auxiliary"],
        "severity": "high",
        "code_impact": "Requires manual equation specification"
      },
      {
        "element_id": "crowding -> migration_rate",
        "warning_type": "polarity_conflict",
        "message": "Link polarity could not be resolved. Set to 'unknown'. Manual review required.",
        "alternatives": ["+", "-"],
        "severity": "medium",
        "code_impact": "Simulation may produce unexpected results"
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
      ],
      "import_map": {
        "PySD": {
          "import": "import pysd",
          "load": "model = pysd.read_vensim('model_name.vlm')",
          "run": "results = model.run()"
        },
        "BPTK-Py": {
          "import": "import bptk",
          "create": "bptk = bptk.BPTK",
          "run": "bptk.run_scenarios()"
        }
      },
      "data_validation": {
        "check_initial_values": "Verify all stocks have initial values",
        "check_units": "Ensure consistent units across linked variables",
        "check_signs": "Validate polarity (+/-) matches causal direction",
        "check_delays": "Identify variables with temporal delays (>0)"
      }
    }
  }
}
```

---

## Error/Warning Registry

For tracking all issues encountered during extraction:

```json
{
  "warning_registry": {
    "registry_id": "WARN-001",
    "timestamp": "ISO-8601",
    "source": "sd_set_3",
    "categories": {
      "type_conflict": {
        "count": 1,
        "examples": ["service_quality"],
        "resolution_status": "reconciled",
        "notes": "Type determined by consensus with highest confidence"
      },
      "polarity_conflict": {
        "count": 1,
        "examples": ["crowding -> migration_rate"],
        "resolution_status": "unknown",
        "notes": "Requires user decision based on domain knowledge"
      },
      "missing_initial_value": {
        "count": 0,
        "notes": "All required stocks have initial values"
      },
      "unit_inconsistency": {
        "count": 0,
        "notes": "All units are consistent"
      }
    },
    "summary": {
      "total_warnings": 2,
      "critical": 0,
      "high": 1,
      "medium": 1,
      "low": 0
    }
  }
}
```

---

## Extensibility Tags

For enabling new downstream processing capabilities:

```json
{
  "extensibility_tags": {
    "simulation_ready": true,
    "diagram_ready": true,
    "quantitative_analysis": true,
    "scenario_planning": true,
    "policy_evaluation": true,
    "data_flow_tracing": true
  }
}
```

---

## Summary of Schema Enhancements

### New Fields Added

1. **Verification Status** (`verification_status`)
   - Tracks model maturity: `complete`, `partial`, `inferred`, `estimated`
   - Essential for downstream processing decisions

2. **Dependencies/Upstream** (`dependencies`)
   - Defines computational ordering and data flow
   - Tracks required variables and upstream dependencies
   - Enables automatic equation ordering

3. **Enhanced Causal Links**
   - `temporal_order`: before/after
   - `causal_strength`: strong/medium/weak
   - More precise causal modeling

4. **Loop Topology**
   - `nodes`, `strength`, `sign_pattern`, `path_length`
   - Enables automated feedback loop analysis

5. **Enhanced Warnings**
   - `severity`: critical/high/medium/low
   - `code_impact`: guidance for implementation
   - More actionable error information

6. **Error/Warning Registry**
   - Categorized tracking of all issues
   - Resolution status monitoring
   - Summary statistics

7. **Extensibility Tags**
   - Flags for downstream capabilities
   - Simulation ready indicators

8. **Python Hints**
   - Library-specific code examples
   - Import maps for PySD/BPTK-Py
   - Data validation checklist

### Implementation Priority

1. **Critical**: `verification_status`, `dependencies`
2. **High**: Enhanced warnings with severity
3. **Medium**: Loop topology, causal strength
4. **Low**: Extensibility tags, Python hints

---

## Confidence Score Reference

| Score | Meaning |
|---|---|
| 1.0 | Confirmed by both SD Set 1 and SD Set 2 |
| 0.8 | Strong unilateral — clear evidence in text |
| 0.6 | Weak unilateral — implied but not explicit |
| 0.5 | Conflict unresolved — requires user review |