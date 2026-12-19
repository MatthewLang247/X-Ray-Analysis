# X-ray Light Curve Analysis — Cataclysmic Variable X10

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Numerical modelling](https://img.shields.io/badge/Methods-Numerical%20Model%20Fitting-475569?style=flat-square)

Honours Astrophysics capstone project exploring the spin period of the asynchronous polar X10 in the globular cluster 47 Tucanae using X-ray observations from the Chandra X-ray Observatory.

## Scientific objective

An asynchronous polar is a magnetic cataclysmic variable in which the spin of the accreting white dwarf and the binary orbital period are not synchronized. This project investigates periodic structure in X-ray light curves to constrain the spin period of X10 through numerical modelling and statistical analysis.

## Peer-reviewed publication

[![DOI](https://img.shields.io/badge/DOI-10.3847%2F1538--4357%2Faec3a6-2563EB?style=flat-square)](https://doi.org/10.3847/1538-4357/aec3a6)

**[Determining the Spin and Orbital Period of the Asynchronous Cataclysmic Variable X10 in 47 Tucanae](https://doi.org/10.3847/1538-4357/aec3a6)**

Daniel Mendoza-Fredes, Craig O. Heinke, **Matthew Lang**, and Asma Hattawi (2026). *The Astrophysical Journal*, **1013**, 152. Published December 10, 2026.

This capstone project is related to a co-authored, peer-reviewed study of the magnetic cataclysmic variable X10. The study combined Lomb–Scargle periodogram analysis with modelling of X-ray emission from the white dwarf's accretion poles to investigate its rotational and orbital behaviour.

### Published findings

| Quantity | Result |
| --- | ---: |
| White dwarf spin period | 4.2683 hours |
| Binary orbital period | 4.6779 hours |
| Spin–orbit asynchronism | 8.8% |
| Chandra observational exposure | 286 ks |

The degree of asynchronism suggests that X10 could be evolving between the intermediate-polar and synchronized-polar regimes.

[Read the open-access publication](https://doi.org/10.3847/1538-4357/aec3a6) · [arXiv preprint](https://arxiv.org/abs/2611.26880)

The values above are findings of the collaborative publication. This repository contains my original capstone analysis scripts and is not presented as the complete reproducible codebase for the published study.

## Technical highlights

- Parsing and processing astronomical time-series observations.
- Extracting observation-specific count rates, exposure times, and uncertainties.
- Constructing periodic models and fitting them to X-ray light curves.
- Nonlinear least-squares fitting using SciPy.
- Evaluating residuals and chi-squared statistics.
- Exploring candidate periods and model uncertainty.
- Visualization of observations, fitted models, and residuals.

## Analysis workflow

```mermaid
flowchart LR
    A[Chandra light curves] --> B[Parse observations]
    B --> C[Calculate count rates and uncertainties]
    C --> D[Fit periodic model]
    D --> E[Residual and chi-squared analysis]
    E --> F[Period investigation]
```

## Repository contents

| File | Purpose |
| --- | --- |
| `main_fit.py` | Processes observation data, constructs model functions, performs curve fitting, and provides plotting and chi-squared analysis routines. |
| `X10_2002_phase_analysis.py` | Phase-analysis script for the 2002 observations. |

## Results and interpretation

The project evaluates how periodic model predictions compare with measured X-ray count rates. Residual plots and chi-squared scans help assess the agreement between model and observations across candidate periods.

<!-- Add an approved light-curve fit or phase-folded plot from your capstone work, with axis labels and a caption. If reproducing a publication figure, include its original attribution and DOI. -->

## Getting started

The main analysis script imports NumPy, SciPy, and Matplotlib:

```bash
python -m venv .venv
```

After activating the virtual environment:

```bash
python -m pip install numpy scipy matplotlib
```

The original analysis expects a local input file named `X10_1ks_Lightcurves_ascii`. This dataset is not included in the public repository. Obtain the appropriate observations and prepare the data in the expected format before executing:

```bash
python main_fit.py
```

These are the main script's original dependencies and invocation, not a verified reproduction recipe. The code uses observation-specific settings that may need adjustment for a new dataset or Python environment.

## Academic context

Completed as part of my Honours Astrophysics degree. The project combines observational astronomy, statistical modelling, numerical optimization, and scientific programming.

## Project status

Original academic research code is retained here as an analysis archive. Potential engineering improvements include separating data ingestion, model evaluation, and visualization; parameterizing observation-specific settings; and adding reproducible example data and tests.

<!-- Add the thesis/report citation, supervisor acknowledgement, and authoritative data archive link if permitted. -->
