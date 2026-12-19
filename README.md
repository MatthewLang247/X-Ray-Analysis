# X-ray Light Curve Analysis — Cataclysmic Variable X10

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Numerical modelling](https://img.shields.io/badge/Methods-Numerical%20Model%20Fitting-475569?style=flat-square)

Honours Astrophysics capstone project exploring the spin period of the asynchronous polar X10 in the globular cluster 47 Tucanae using X-ray observations from the Chandra X-ray Observatory.

## Scientific objective

An asynchronous polar is a magnetic cataclysmic variable in which the spin of the accreting white dwarf and the binary orbital period are not synchronized. This project investigates periodic structure in X-ray light curves to constrain the spin period of X10 through numerical modelling and statistical analysis.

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

<!-- Insert the verified best-fit period, uncertainty, and interpretation from your final capstone report. Add an actual light-curve fit or phase-folded plot with axis labels and a caption. Do not infer the final period from hardcoded trial parameters. -->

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
