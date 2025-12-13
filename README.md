# Robotics and Manufacturing Job Creation

This repository contains Sprints 1–3 of an Applied Data Science Project (ADSP) examining the relationship between robot adoption and manufacturing job creation across U.S. regions and industries. The project combines exploratory data analysis, predictive machine learning, and causal inference to distinguish correlation from causal effects in observational economic data.

## Project Overview
- Outcome variable: Job creation rate
- Treatment variable: Robot integrator presence
- Data source: Robot Hubs dataset (Brynjolfsson et al., 2023)
- Methods: Exploratory data analysis, Random Forest regression, decision trees, and Double Machine Learning

## Repository Structure (Ignore CCDS Structure)
- `sprint_2/`: Exploratory data analysis and insight development
- `sprint_3/`: Predictive modeling, causal analysis, and evaluation

Each sprint folder contains code, figures, and documentation relevant to that phase of the project.
# Robotics

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

Robotics Project for Information Science

## Project Organization

```
├── LICENSE            <- Open-source license if one is chosen
├── Makefile           <- Makefile with convenience commands like `make data` or `make train`
├── README.md          <- The top-level README for developers using this project.
├── data
│   ├── external       <- Data from third party sources.
│   ├── interim        <- Intermediate data that has been transformed.
│   ├── processed      <- The final, canonical data sets for modeling.
│   └── raw            <- The original, immutable data dump.
│
├── docs               <- A default mkdocs project; see www.mkdocs.org for details
│
├── models             <- Trained and serialized models, model predictions, or model summaries
│
├── notebooks          <- Jupyter notebooks. Naming convention is a number (for ordering),
│                         the creator's initials, and a short `-` delimited description, e.g.
│                         `1.0-jqp-initial-data-exploration`.
│
├── pyproject.toml     <- Project configuration file with package metadata for 
│                         Robotics Module and configuration for tools like black
│
├── references         <- Data dictionaries, manuals, and all other explanatory materials.
│
├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
│   └── figures        <- Generated graphics and figures to be used in reporting
│
├── requirements.txt   <- The requirements file for reproducing the analysis environment, e.g.
│                         generated with `pip freeze > requirements.txt`
│
├── setup.cfg          <- Configuration file for flake8
│
└── Robotics Module   <- Source code for use in this project.
    │
    ├── __init__.py             <- Makes Robotics Module a Python module
    │
    ├── config.py               <- Store useful variables and configuration
    │
    ├── dataset.py              <- Scripts to download or generate data
    │
    ├── features.py             <- Code to create features for modeling
    │
    ├── modeling                
    │   ├── __init__.py 
    │   ├── predict.py          <- Code to run model inference with trained models          
    │   └── train.py            <- Code to train models
    │
    └── plots.py                <- Code to create visualizations
```

--------

