# Metabolic Engineering Portfolio

Computational strain-design and bioprocess-analysis work in Python, applied to *Corynebacterium glutamicum* — combining wet-lab metabolic engineering with genome-scale modeling.

**Author:** Obed Jackson Amoah, PhD (Biotechnology & Biochemistry) — microbial strain engineering, fermentation, and in-silico pathway design.

---

## What's here

| Notebook | What it does |
|---|---|
| **01_fermentation_analysis** | Load, clean, and plot a fermentation titer time-course (pandas, matplotlib). |
| **02_fermentation_metrics** | Compute core bioprocess metrics from raw data — specific growth rate (μ), product yield (Yp/s), and volumetric productivity — and tabulate engineered vs wild-type performance. |
| **03_FBA** | Flux Balance Analysis and in-silico gene knockouts on a core metabolic model; essential vs dispensable reaction analysis. |
| **04_cglutamicum_modeling_YdhE_design** | Full genome-scale analysis of *C. glutamicum* (iCGB21FR, 1,539 reactions): FBA, byproduct knockouts, L-glutamate production envelope, growth-coupling analysis, **and the in-silico design of a heterologous YdhE polyphenol-glucosylation pathway** with a UDP-glucose (galU/pgm) supply-bottleneck analysis. |

## Methods & tools
Python · pandas · matplotlib · **COBRApy** (flux balance analysis, production envelopes, model editing) · genome-scale metabolic modeling.

## Models & data
- Genome-scale model: **iCGB21FR**, *C. glutamicum* ATCC 13032, from the BioModels database (ID `MODEL2102050001`). Downloaded programmatically within the notebook.
- Fermentation datasets here are **simulated** and used to demonstrate the analysis workflow — they are not experimental results.

## Note
FBA results reflect stoichiometric / mass-balance predictions (which reactions must carry flux, and relative yields), not enzyme kinetics or absolute titers.
