# Metabolic Engineering Portfolio

Computational strain-design and bioprocess-analysis work in Python, applied to *Corynebacterium glutamicum* — spanning genome-scale modeling, constraint-based analysis, strain design, machine learning, omics integration, computational enzyme engineering, kinetic modeling, and genome-scale model building & QC, and design of experiments, Bayesian optimization, protein language models,thermodynamic pathway analysis, microbiome/metagenomics analysis, enzyme-constrained modeling,flux sampling and bioinformatics for cloning.  Bridges wet-lab metabolic engineering with in-silico methods.

**Author:** Obed Jackson Amoah, PhD (Biotechnology & Biochemistry) — microbial strain engineering, fermentation, and in-silico pathway design.

---

## What's here

| Notebook | What it does |
|---|---|
| **01_fermentation_analysis** | Load, clean, and plot a fermentation titer time-course (pandas, matplotlib). |
| **02_fermentation_metrics** | Core bioprocess metrics — specific growth rate (μ), product yield (Yp/s), volumetric productivity — engineered vs wild-type. |
| **03_FBA** | Flux Balance Analysis and in-silico gene knockouts on a core model; essential vs dispensable reaction analysis. |
| **04_cglutamicum_model** | Genome-scale model of *C. glutamicum* (iCGB21FR, 1,539 reactions) — loading, FBA, growth and byproduct secretion, L-glutamate production envelope. |
| **04_cglutamicum_modeling_YdhE_design** | In-silico design of a heterologous **YdhE** glucosylation pathway on the genome-scale model — UDP-glucose (galU/pgm) bottleneck analysis and growth-coupling. |
| **06_titer_ml_predictor** | Machine-learning titer prediction (Random Forest) from process variables, with feature-importance ranking. |
| **09_oxygen_overflow** | Oxygen sweep mapping the respiro-fermentative transition — growth and byproduct (succinate/lactate/acetate) secretion vs dissolved-oxygen capacity. |
| **10_gene_essentiality** | Genome-wide single-gene deletion analysis — essential vs dispensable genes for growth on the iCGB21FR model. |
| **11_phenotype_phase_plane** | Phenotype phase-plane analysis — growth and product formation mapped across paired substrate / oxygen uptake constraints. |
| **12_flux_variability** | Flux Variability Analysis (FVA) — the feasible flux range of each reaction at optimal growth; rigid vs flexible pathways. |
| **13_omics_integration** | Integrating transcriptomic data into the genome-scale model (E-Flux-style constraints) for condition-specific flux predictions. |
| **14_strain_design_apigenin_glucoside** | In-silico strain design for apigenin-glucoside production — FSEOF target ranking, galU as the UDP-glucose bottleneck, production-envelope analysis. |
| **15_strain_design_maysin** | Manuscript-grade in-silico maysin design — literature-corrected UDP-rhamnose route, FSEOF + capacity scan (galU/pgm carry 2× load), CGXII-medium levers, dynamic fermentation, yield analysis. |
| **16_enzyme_structure** | Computational enzyme engineering — glycosyltransferase active-site mapping, ESMFold structure prediction & superposition, and O/C/N glycosylation-type verification of a bacterial C-glycosyltransferase (YdhE) against the VvGT1 (PDB 2C9Z) crystal structure. Biopython · py3Dmol · ESMFold. |
| **17_kinetic_modeling** | Kinetic (ODE / Michaelis-Menten) modeling of glycoside biosynthesis in Tellurium — enzyme saturation, the UDP-glucose (galU) supply bottleneck, metabolic control analysis (engineer the limiting step), and a two-branch maysin competition that reproduces the genome-scale "galU 2× load" from reaction rates. Tellurium · libRoadRunner. |
| **18_model_building_qc** | Genome-scale model building & quality control — a memote QC report on iCGB21FR (146 tests scored across consistency / annotation / SBO), interpretation of the binary stoichiometric-consistency test, and a hand-built, mass-balanced, SBO-annotated mini-model exported to SBML. memote · COBRApy. |
| **19_doe_rsm** | Design of Experiments & Response Surface Methodology for process optimization — the one-factor-at-a-time trap, a 2² factorial design with interaction and curvature detection, and a Central Composite Design fitted to a quadratic response surface to locate the optimum. pyDOE3 · statsmodels. |
| **20_bioinformatics_toolkit** | Bioinformatics toolkit for cloning — codon optimization for *C. glutamicum*, Codon Adaptation Index (CAI) scoring, restriction-site scanning, and gene "domestication" (removing internal restriction sites by synonymous codon swaps while preserving the protein). Biopython · python_codon_tables. |
| **21_bayesian_optimization** | Bayesian optimization for adaptive experiment design — a Gaussian-process surrogate with Expected-Improvement acquisition (scikit-optimize) that proposes each next experiment on the fly, converging on a process optimum in ~20 runs with no fixed design. The ML-driven successor to DoE/RSM. scikit-optimize. |
| **22_protein_ml_esm** | Protein language model (ESM-2) for enzyme engineering — zero-shot mutation-effect scoring across YdhE: the model independently flags the active-site residues mapped in nb 16 as most constrained, and a whole-protein constraint landscape separates essential (catalytic/structural) from tolerant (mutable) positions. PyTorch · fair-esm. |
| **23_thermodynamics** | Thermodynamic pathway analysis — per-reaction ΔG′ at physiological concentrations and a Max-min Driving Force (MDF) linear program that tunes metabolite levels to test step-by-step feasibility and locate the thermodynamic bottleneck of the glucoside pathway. numpy · scipy. |
| **24_microbiome_analysis** | Microbiome / 16S metagenomics analysis in Python — feature table → alpha diversity (Shannon/Simpson) → beta diversity (Bray-Curtis PCoA + PERMANOVA) → differential-abundance biomarker discovery (LEfSe/MaAsLin-style, FDR-controlled). The interpretation layer of a QIIME-style pipeline. scikit-bio · scipy · statsmodels. |
| **25_enzyme_constrained_fba** | Enzyme-constrained FBA (ecFBA / GECKO-style) — a proteome-budget constraint on FBA that predicts overflow metabolism: plain FBA overpredicts growth and misses fermentation, while ecFBA reproduces the respiration→fermentation switch as substrate uptake rises. Bridges enzyme cost and genome-scale flux. COBRApy. |
| **26_flux_sampling** | Flux sampling of the near-optimal solution space (COBRApy OptGP) — quantifies which reaction fluxes are robustly determined (low CV) vs. flexible, and recovers metabolic coupling from the correlation structure, including the acetate-overflow-vs-respiration trade-off that ecFBA (nb 25) predicts mechanistically. COBRApy. |
| **27_molecular_docking** | Molecular docking (AutoDock Vina) of GDP-L-fucose into an ESMFold model of WbgL — convergent strong binding (−9.8 kcal/mol) in a pocket whose contacts overlap 7-for-7 with the ESM-2 constraint map; a mechanistically coherent donor site (Gly loop + Arg/His phosphate coordination + aromatic guanine stacking + Asp164 catalytic candidate). AutoDock Vina · Open Babel · Biopython. |
| **28_dynamic_fba** | Dynamic FBA — couples FBA with ODE integration (Michaelis-Menten uptake) to simulate a batch fermentation's time-course from the genome-scale model; reproduces glucose depletion, O₂-limited acetate overflow, and the diauxic shift to acetate reuptake. The mechanistic upgrade to a fitted Monod model. COBRApy. |
| **29_rnaseq_deseq2** | Bulk RNA-seq differential expression with PyDESeq2 — size-factor normalization, dispersion shrinkage, negative-binomial GLM and Wald test on a simulated WT-vs-engineered experiment; volcano plot and validation (precision 98%, sensitivity 75% recovering planted DE genes). The standard transcriptomics workflow for strain characterization. PyDESeq2. |
| **30_deep_learning_sequences** | Deep learning for DNA — a 1D CNN (PyTorch) predicting promoter strength from one-hot sequence (test R² ≈ 0.70), whose convolutional filters independently rediscover the planted TATAAT-like motif (learnable PWMs). Covers mini-batch vs full-batch optimization and early stopping. PyTorch. |
| **31_community_modeling** | Microbial community modeling — community dynamic FBA of a two-species cross-feeding consortium (glucose specialist overflows acetate; acetate specialist grows only on that byproduct). Demonstrates syntrophy and obligate metabolic interdependence from coupled genome-scale models. COBRApy. |
| **32_genome_mining_GTs** | Targeted genome mining — HMM domain search (pyhmmer + Pfam GT models) across the C. glutamicum proteome, finding 18 glycosyltransferases (all cell-envelope GT2/GT4) and zero small-molecule UGTs (GT1/UDPGT). Quantitatively confirms the clean-chassis rationale for transplanting heterologous GTs. pyhmmer · Pfam. |
| **33_qsar_solubility** | AI for drug discovery (QSAR) — predicting aqueous solubility (logS) from molecular structure on the ESOL benchmark: RDKit descriptors + Morgan fingerprints → Random Forest (test R² 0.87, RMSE 0.78), with MolLogP recovered as the dominant driver. The core ADMET prediction pipeline. RDKit · scikit-learn. |
| **34_molecular_generation** | Generative AI drug discovery — LSTM SMILES generator (PyTorch) + drug-likeness filter + AutoDock Vina 3-target profiling (AChE/COX-2/DPP-4) + MPO triage + retrosynthesis + NP-likeness biosynthesizability analysis, plus reward-biased generation steering the model into natural-product space (NP-likeness −0.2→+2.2) while exposing and fixing reward-hacking with a multi-objective reward. Full generate→dock→triage→steer pipeline fusing AI drug design with metabolic-engineering thinking. PyTorch · RDKit · Vina. |
| **35_gnn_molecules** | Graph Neural Network for molecular property prediction — a message-passing GCN built from scratch in pure PyTorch (atom-graph featurization, normalized adjacency, mean-pool readout) predicting ESOL solubility and beating a structural-fingerprint Random Forest (R² 0.82 vs 0.71). The foundational graph-learning skill under modern molecular ML. PyTorch · RDKit. |
| **36_rl_molecular_generation** | Reinforcement learning for de novo molecular design — REINFORCE policy gradients steering a pretrained SMILES generator toward a QED objective (validity 52%→99%, QED up), with a moving-average baseline. The principled successor to nb-34's hill-climb and the foundation of GFlowNet/RxnFlow. PyTorch · RDKit. |**Goal:** build a message-passing GNN from scratch (pure PyTorch) that predicts aqueous solubility directly from the molecular graph, and benchmark it against a fingerprint + Random Forest baseline.

## Workflow
1. ESOL/Delaney dataset; featurize each molecule as a graph — atom feature matrix (X) + bond adjacency (A).
2. GCN: normalized adjacency (Â = D^−½(A+I)D^−½), 3 message-passing layers, mean-pool readout, MLP head (pure PyTorch, no PyTorch Geometric).
3. Train (standardized target); evaluate R²/RMSE on a held-out test set vs fingerprint + Random Forest on the same split.

### Key findings
- The GNN beats the structural-fingerprint RF baseline: **R² 0.824 vs 0.713, RMSE 0.93 vs 1.18** — learned graph features outperform a fixed fingerprint.
- Nuance: nb-33's *descriptor*-based RF (MolLogP) scored ~0.87 — a hand-picked prior beats learning-from-scratch when you already know the governing descriptor (logP↔solubility). The GNN's advantage is generality: no chemistry knowledge injected.
- Foundational skill: GNNs underpin modern molecular ML (GFlowNet/RxnFlow, co-folding, ADMET).

**Tools**: PyTorch (hand-rolled GCN) · RDKit (graph featurization) · scikit-learn (RF baseline).
*Small-data regime (~1.1k molecules); GNN advantage grows with dataset size and task complexity.*
## Methods & tools
Python · pandas · NumPy · matplotlib · **COBRApy** (FBA, FVA, FSEOF, phenotype phase planes, gene essentiality, production envelopes, model editing) · **scikit-learn** (Random Forest) · **Biopython / py3Dmol** (structural bioinformatics) · **Tellurium** (kinetic / ODE modeling) **memote** (model quality control) · genome-scale metabolic modeling, **pyDOE3 / statsmodels** (design of experiments, response-surface modeling) **scikit-optimize** (Bayesian optimization) · **PyTorch / fair-esm** (protein language models) ·**scipy** (thermodynamic MDF optimization) .**scikit-bio** (microbiome diversity & ordination) · **Biopython** (sequence analysis, codon optimization) · genome-scale metabolic modeling. · genome-scale metabolic modeling. 
## Models & data
- Genome-scale model: **iCGB21FR**, *C. glutamicum* ATCC 13032, from BioModels (ID `MODEL2102050001`), downloaded within the notebook.
- Protein structures: VvGT1 crystal (PDB **2C9Z**); YdhE structure predicted with **ESMFold**.
- Fermentation / omics datasets here are **simulated** to demonstrate the analysis workflows — they are not experimental results.

## Note
FBA / FVA results reflect stoichiometric / mass-balance predictions, not enzyme kinetics or absolute titers. Kinetic models use representative parameters to illustrate mechanism and control, not values fitted to measured constants. ML and omics notebooks use synthetic data to illustrate method and interpretation. In-silico enzyme predictions require experimental validation (e.g. product NMR for glycosylation type).
