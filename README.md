# Machine Gnostics Workshop 02
### GM-ICON 2026 · Burst Pressure Interval Analysis

> *When five measurements must guide a safety decision — which statistical interval do you trust?*

---

## What This Workshop Is About

This workshop tackles a real-world reliability engineering problem: you have just burst-tested **5 decommissioned heat exchanger shells** damaged by High-Temperature Hydrogen Attack (HTHA), and based on those five numbers alone you need to define a safe pressure limit for the identical shells still in service.

The notebook walks you through two competing approaches — **classical statistics** and **Machine Gnostics** — comparing them head-to-head on the same small dataset, and building a practical, visual understanding of why the choice of method matters for safety-critical decisions.

---

## Notebook at a Glance

| # | Notebook | Topic | Open in Colab |
|---|---|---|---|
| 01 | [`notebook_01_burst_pressure.ipynb`](notebook_01_burst_pressure.ipynb) | Burst Pressure Interval Analysis — Classical Stats vs Machine Gnostics EGDF | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nirmalparmarphd/machinegnostics-workshop-02/blob/main/notebook_01_burst_pressure.ipynb) |

---

## Learning Objectives

By the end of this workshop you will be able to:

1. **Explain** why classical statistics (Confidence Interval and Prediction Interval) often fail on small engineering datasets
2. **Compute** a 95% Confidence Interval and Prediction Interval using the Student's *t*-distribution
3. **Apply** Machine Gnostics EGDF (Estimating Global Distribution Function) to the same dataset
4. **Interpret** the difference between a *Tolerance Interval* (precision of the centre) and a *Typical Interval* (spread of individual measurements)
5. **Compare** all methods visually using overlapping error bar plots
6. **Make** practical engineering decisions using the correct interval for each type of question

---

## Background: The Engineering Scenario

**Shell and Tube Heat Exchangers (STHEs)** are workhorses in oil refinery operations. Prolonged exposure to hydrogen at elevated temperatures causes **High-Temperature Hydrogen Attack (HTHA)** — hydrogen atoms diffuse into the steel and form methane gas pockets, leading to internal cracking and localised wall thinning that is often invisible from the outside.

Because HTHA does not degrade metal uniformly, the burst pressure of shells from the same batch can vary significantly. We have **5 retired shell segments**, each destructively tested:

| Sample ID | Failure Pressure | Condition |
|:---|:---:|:---|
| STHE-01 | 38.2 MPa | Minor pitting on inner surface |
| STHE-02 | 44.5 MPa | Near-nominal — least degraded |
| STHE-03 | 31.0 MPa | ⚠ Significant localised thinning |
| STHE-04 | 41.2 MPa | Uniform corrosion layer |
| STHE-05 | 36.8 MPa | Micro-cracking detected at welds |

> **Nominal Design Burst Pressure:** 45 MPa  
> **New observation to assess:** STHE-06 burst at **29.0 MPa** — is it an outlier?

---

## Concepts Covered

### Classical Statistics
- **Confidence Interval (CI)** — quantifies uncertainty about the *true mean*; uses the Student's *t*-distribution to penalise small samples
- **Prediction Interval (PI)** — estimates where the *next individual measurement* will fall; always wider than the CI
- **The small-sample problem** — with *n* = 5, the *t*-multiplier is 2.78 vs 1.96 for large samples, inflating intervals by ~40%

### Machine Gnostics
- **EGDF (Estimating Global Distribution Function)** — fits an empirical cumulative distribution directly to the data; no normality assumption required
- **Tolerance Interval [Z0L, Z0U]** — the range within which the true mean varies; analogous to a CI but derived non-parametrically with ~99.99% confidence
- **Typical Interval [ZL, ZU]** — the expected normal operating range of individual measurements; any observation outside this range is a statistical outlier

### Key Comparison

| Question | Use This Interval |
|---|---|
| Where does the true mean lie? | Statistical CI · EGDF Tolerance |
| Where will the next shell fail? | Statistical PI · EGDF Typical |
| Practical maintenance pressure threshold | **EGDF Typical lower bound `ZL`** |
| Precision of the mean for standards reporting | **EGDF Tolerance `[Z0L, Z0U]`** |

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Python** | 3.9 or higher |
| **Packages** | `numpy`, `scipy`, `matplotlib`, `machinegnostics` |
| **Concepts** | Basic statistics — mean, standard deviation, confidence intervals |
| **Background** | Familiarity with engineering safety margins is helpful but not required |

Install dependencies:

```bash
pip install numpy scipy matplotlib machinegnostics
```

---

## Getting Started

```bash
git clone https://github.com/your-org/machinegnostics-workshop-02.git
cd machinegnostics-workshop-02
jupyter lab
```

Open `notebook_01_burst_pressure.ipynb` and **run cells in order** — each cell builds on the variables created before it. Estimated reading and working time: **20–30 minutes**.

---

## Workshop Roadmap

```
Problem Setup
    → Step 1: Import Libraries & Load Data
        → Step 2: Classical Statistical Analysis (CI + PI)
            → Step 3: The "Statistical Fog" — Why Classical Methods Struggle
                → Step 4: Machine Gnostics EGDF Interval Analysis
                    → Step 5: Visual Comparison — Error Bar Plot
                        → Step 6: Conclusions & Engineering Takeaways
```

---

## Key Takeaway

> The EGDF **Tolerance Interval** is ~4.7× narrower than the classical CI — derived from the same 5 data points.  
> The EGDF **Typical Interval** lower bound (~32.6 MPa) gives a practical, data-anchored safety threshold.  
> The classical **Prediction Interval** lower bound (~23 MPa) is a parametric extrapolation that goes well beyond any observed value, making it operationally paralysing.

When *n* is small and variance reflects real physical differences between specimens rather than random noise, **Machine Gnostics intervals give tighter, more actionable bounds**.

---

## References & Further Reading

- **API 579-1 / ASME FFS-1** — Fitness-for-Service standard for pressure vessels
- **API 941** — Steels for Hydrogen Service at Elevated Temperatures and Pressures
- **NACE MR0103** — Materials Resistant to Sulfide Stress Cracking in Corrosive Petroleum Refining Environments
- **Machine Gnostics** — [machinegnostics.com](https://www.machinegnostics.com)

---

## Next Steps

After completing this workshop, consider exploring:
- **ELDF** (Empirical Lower Distribution Function) for maximum conservatism on the lower tail
- **Bayesian credible intervals** as an alternative small-sample approach
- **Fuzzy / Possibility Theory** for datasets where each data point represents a distinct physical state rather than a random draw

---

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file included in this repository.

---

*Workshop materials prepared for GM-ICON 2026.*
