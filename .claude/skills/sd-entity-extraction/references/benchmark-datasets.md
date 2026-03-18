# Benchmark Datasets for SD Entity Extraction

Use these datasets to evaluate and test the skill.

---

## Tier 1 — System Dynamics Native (Primary)

### 1. SD Bot Dataset (Hosseinichimeh et al., 2024)
- **Paper:** "From Text to Map: A System Dynamics Bot for Constructing Causal Loop Diagrams"
  *System Dynamics Review*, 2024. arXiv:2402.11400
- **GitHub:** `bear96/System-Dynamics-Bot`
- **Contents:**
  - Dataset A: 20 CLDs with associated source texts from SD literature
  - Dataset B: 30 participant responses to the Lake Urmia Vignette + expert-coded CLDs
- **What's labeled:** Variables, causal links with polarities, feedback loops
- **Baseline to beat:** ~60% link identification, 66–83% loop identification
- **Best for:** Evaluating full pipeline (Pass 1–4)

### 2. Liu & Keith Textbook CLD Dataset (2025)
- **Paper:** "Leveraging Large Language Models for Automated Causal Loop Diagram Generation"
  arXiv:2503.21798 / SSRN:4906094
- **Contents:** Dynamic hypotheses from leading SD textbooks + expert CLDs
- **What's labeled:** Variables as noun phrases, directed causal edges
- **Best for:** Testing Pass 1 and Pass 3 (simple, well-structured texts)

---

## Tier 2 — Causal NLP Datasets (Transferable)

Use these to evaluate causal relation extraction quality in Passes 2 and 3.

### 3. SemEval-2010 Task 8
- **Size:** 10,674 sentences, 1,325 causal instances
- **Access:** https://github.com/sahitya0000/Relation-Classification
- **Format:** Sentence pairs with cause/effect entity spans labeled
- **Best for:** Evaluating ENT Set causal relation extraction (Pass 2)
- **Note:** Most widely benchmarked dataset; F1 scores commonly reported for comparison

### 4. MAVEN-ERE (Wang et al., 2022)
- **Size:** 103,193 sentences, 57,992 causal instances
- **Access:** https://github.com/THU-KEG/MAVEN-ERE
- **Best for:** Stress-testing at scale; complex multi-hop causality

### 5. EventStoryLine (Caselli & Vossen, 2017)
- **Size:** 7,275 sentences, 5,519 instances
- **Format:** Both explicit and implicit causality annotated
- **Best for:** Testing implicit causality detection (important for policy documents)

### 6. BECauSE 2.0 (Dunietz et al., 2017)
- **Size:** 1,803 sentences, 1,634 instances
- **Format:** High-quality span-level causal annotations
- **Best for:** Evaluating cause/effect span quality

### 7. CausalTimeBank (Mirza et al., 2014)
- **Size:** 11,000 sentences, 318 causal instances
- **Access:** https://hlt-nlp.fbk.eu/technologies/causal-timebank
- **Best for:** Temporal + causal reasoning; event sequences

### 8. PDTB 2.0
- **Size:** 9,190 causal + 72,135 non-causal examples from WSJ articles
- **Best for:** Implicit causality (no explicit causal markers) — common in policy documents

---

## Evaluation Metrics

### For variable extraction:
- **Precision:** Extracted variables that are correct / total extracted
- **Recall:** Correct variables found / total ground-truth variables
- **F1:** Harmonic mean of precision and recall
- **Type accuracy:** % of correctly extracted variables also assigned the correct SD type

### For link extraction:
- **Link F1:** As above but for causal links
- **Polarity accuracy:** % of correct links where polarity is also correct

### For loop detection:
- **Loop precision/recall:** As above but matching complete loop paths
- **Loop type accuracy:** % correct reinforcing vs balancing classification

### Recommended reporting format:
```
SD Set 1:  P=0.xx  R=0.xx  F1=0.xx  (type_acc=0.xx)
SD Set 2:  P=0.xx  R=0.xx  F1=0.xx  (type_acc=0.xx)
SD Set 3:  P=0.xx  R=0.xx  F1=0.xx  (type_acc=0.xx)
SD Set 4:  P=0.xx  R=0.xx  F1=0.xx  (type_acc=0.xx)
Baseline (SD Bot 2024): F1≈0.60
```