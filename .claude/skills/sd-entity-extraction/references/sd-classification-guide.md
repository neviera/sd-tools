# SD Classification Guide

Use this guide during Pass 3 to classify ENT Set entities into SD types.

---

## The Core Test: Does It Accumulate?

The most reliable classification heuristic is the **accumulation test**:

> "If the process driving this variable stopped completely for a period of time,
> would the variable retain its current value?"

- **YES** → likely a **Stock**
- **NO** (it would immediately go to zero or some baseline) → likely a **Flow** or **Auxiliary**

---

## Stock

**Definition:** A quantity that accumulates or depletes over time. Has memory — its value at
time T depends on its entire history.

**Language signals in text:**
- "the number of...", "total amount of...", "level of..."
- "has been building up", "accumulated", "depleted over time"
- "inventory", "population", "capital", "trust", "backlog", "debt"
- Past tense descriptions of how something grew or shrank

**Examples:**
| Entity | Why it's a Stock |
|---|---|
| "number of unemployed workers" | Accumulates/depletes as people enter/leave unemployment |
| "public trust in institutions" | Builds slowly, erodes slowly — has inertia |
| "outstanding loan balance" | Increases with borrowing, decreases with repayment |
| "pollution level in the lake" | Accumulates from inflows, reduces via decay |

**Unit pattern:** Usually a noun without "/time" (people, kg, USD, index points)

**Equation pattern:** `INTEG(inflows - outflows, initial_value)`

---

## Flow

**Definition:** The rate of change of a stock. Always expressed per unit time. Has no memory
of its own — it affects stocks but does not itself accumulate.

**Language signals in text:**
- "rate of...", "speed of...", "per year/month/day"
- "hiring", "firing", "births", "deaths", "investment", "spending"
- Verbs of motion/change: "entering", "leaving", "growing", "declining"

**Examples:**
| Entity | Why it's a Flow |
|---|---|
| "annual hiring rate" | Rate at which workers enter employment stock |
| "erosion of trust" | Rate at which trust stock decreases |
| "investment per year" | Rate at which capital stock increases |
| "disease incidence" | Rate at which people enter infected stock |

**Unit pattern:** Always has "/time" (people/year, USD/month, kg/day)

**Equation pattern:** `flow = stock * fractional_rate` or `flow = f(auxiliaries)`

**Critical check:** Every flow must be connected to at least one stock. A "flow" with no
stock connections should be reclassified as an auxiliary.

---

## Auxiliary Variable

**Definition:** A computed intermediate variable that mediates between stocks, flows, and
parameters. No memory — it is recalculated at every timestep from current values.

**Language signals in text:**
- "ratio of...", "fraction of...", "relative...", "perceived...", "average..."
- "which is determined by", "depends on", "calculated from"
- Comparative or relational language

**Examples:**
| Entity | Why it's an Auxiliary |
|---|---|
| "unemployment rate" | Computed: unemployed / labor_force |
| "perceived service quality" | Computed from capacity and demand |
| "crowding ratio" | Computed: population / available_space |
| "average income" | Computed: total_income / number_of_earners |

**Unit pattern:** Often dimensionless, or a ratio (people/capacity, USD/person)

**Equation pattern:** `aux = f(stocks, other_auxiliaries, parameters)`

---

## Parameter

**Definition:** An externally set value that influences the system but is not driven by the
system itself. Changes only when explicitly changed by a policy or external event.

**Language signals in text:**
- "policy sets...", "government mandates...", "fixed at..."
- "the rate is assumed to be...", "we assume..."
- "tax rate", "subsidy level", "regulatory limit"

**Examples:**
| Entity | Why it's a Parameter |
|---|---|
| "tax rate" | Set by policy, not computed from system state |
| "normal birth rate" | A demographic constant used in equations |
| "subsidy per unit" | Externally determined incentive |

**Unit pattern:** Varies — often the unit needed to make equations dimensionally consistent

---

## Constant

**Definition:** A fixed numeric value that never changes during a simulation run. Truly
invariant (unlike parameters which can be changed between runs for policy analysis).

**Examples:** Physical constants, conversion factors, lookup table values

---

## Common Misclassifications

### "Quality" variables
- "service quality", "product quality", "air quality" — usually **Auxiliary** (computed)
- UNLESS the text implies it builds up slowly with investment → **Stock**

### "Pressure" or "stress" variables
- "financial pressure", "social stress" — usually **Auxiliary** (a signal)
- UNLESS described as accumulating over time → **Stock** (e.g., "accumulated stress")

### "Investment" variables
- "investment" alone → usually **Flow** (rate of spending)
- "total investment made" → **Stock** (accumulated amount)
- "investment decision" → **Auxiliary** (computed signal that drives a flow)

### "Demand" variables
- "demand rate" → **Flow**
- "unfulfilled demand" / "demand backlog" → **Stock**
- "desired demand" / "indicated demand" → **Auxiliary**

### "Information" and "perception" variables
- Almost always **Auxiliary** unless explicitly described as slow-changing perception
- "perceived population" with a smoothing delay → **Stock** (information stock)

---

## Loop Classification

**Reinforcing (R) loop:**
- Follow the loop: does an initial increase eventually produce more increase?
- Even number of negative links (0, 2, 4...) in the loop
- Associated behavior: exponential growth or collapse

**Balancing (B) loop:**
- Follow the loop: does an initial increase eventually produce pressure to decrease?
- Odd number of negative links (1, 3...) in the loop
- Associated behavior: goal-seeking, oscillation, stabilization

**Minimum loop requirement:**
- Must contain at least one **stock**
- Must be a closed causal path (every variable connects back to itself eventually)