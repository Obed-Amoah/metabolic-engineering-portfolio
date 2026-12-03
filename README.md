# Metabolic Engineering Portfolio

Computational strain-design and bioprocess-analysis work in Python, applied to *Corynebacterium glutamicum* — bridging wet-lab metabolic engineering with genome-scale modeling, machine learning, and omics analysis.

**Author:** Obed Jackson Amoah, PhD (Biotechnology & Biochemistry) — microbial strain engineering, fermentation, and in-silico pathway design.

---

## What's here

| Notebook | What it does |
|---|---|
| **01_fermentation_analysis** | Load, clean, and plot a fermentation titer time-course (pandas, matplotlib). |
| **02_fermentation_metrics** | Compute core bioprocess metrics — specific growth rate (μ), product yield (Yp/s), volumetric productivity — comparing engineered vs wild-type. |
| **03_FBA** | Flux Balance Analysis and in-silico gene knockouts on a core model; essential vs dispensable reaction analysis. |
| **04_cglutamicum_modeling_YdhE_design** | Genome-scale analysis of *C. glutamicum* (iCGB21FR, 1,539 reactions): FBA, byproduct knockouts, L-glutamate production envelope, growth-coupling, and in-silico design of a heterologous **YdhE** glucosylation pathway with a UDP-glucose (galU/pgm) bottleneck analysis. |
| **05_dynamic_fermentation** | Dynamic FBA — a simulated batch-fermentation time-course (biomass + glucose) predicted from the genome-scale model. |
| **06_titer_ml_predictor** | Machine-learning titer prediction (Random Forest) from process variables, with feature-importance ranking. |
| **07_rnaseq_differential_expression** | RNA-seq differential-expression analysis (fold-change, FDR correction) with a volcano plot. |
| **08_automated_knockout_search** | Automated combinatorial knockout search ("mini-OptKnock") built on COBRApy — demonstrates epistasis (greedy search fails), exhaustive pair/triple search, a biology-driven negative result for glutamate coupling, and a successful growth-coupled succinate design (ΔMDH ΔICL → +55% forced succinate at ~99% of wild-type growth). |
| **09_oxygen_overflow** | Oxygen sweep mapping the respiro-fermentative transition of *C. glutamicum* — growth and byproduct (succinate/lactate/acetate) secretion vs dissolved-oxygen capacity, producing a dissolved-oxygen control map for product selection. |

##Computational strain-design and bioprocess-analysis work in Python, applied to *Corynebacterium glutamicum* — spanning genome-scale modeling, automated knockout-based strain design, machine learning, omics analysis, and bioprocess/aeration optimization.
Methods & tools
Python · pandas · NumPy · matplotlib · **COBRApy** (FBA, production envelopes, model editing) · **scikit-learn** (Random Forest) · **scipy / statsmodels** (statistics, FDR) · genome-scale metabolic modeling.

## Models & data
- Genome-scale model: **iCGB21FR**, *C. glutamicum* ATCC 13032, from BioModels (ID `MODEL2102050001`), downloaded within the notebook.
- All datasets here are **simulated** to demonstrate the analysis workflows — they are not experimental results.

## Note
FBA results reflect stoichiometric / mass-balance predictions, not enzyme kinetics or absolute titers. ML and omics notebooks use synthetic data to illustrate method and interpretation.
