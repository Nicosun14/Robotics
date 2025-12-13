# Sprint 3: Modeling and Causal Analysis

Sprint 3 builds on the insights developed in Sprint 2 by implementing predictive and causal machine learning models to evaluate the relationship between robot adoption and manufacturing job creation rates. The primary objective of this sprint is to assess how well job creation can be predicted using observed economic and industry features, while also distinguishing predictive relationships from potential causal effects.

Multiple modeling approaches are implemented to balance interpretability, flexibility, and performance. Predictive models include Ridge regression as a linear benchmark, decision tree regression as an interpretable nonlinear model, and Random Forest regression as a high-performance ensemble method. These models are evaluated using train, validation, and test splits constructed with group-aware partitioning to prevent geographic leakage across Core-Based Statistical Areas.

In addition to predictive modeling, Sprint 3 incorporates a Double Machine Learning framework to estimate the causal effect of robot integrator presence on job creation rates. This approach uses machine learning models to control for high-dimensional confounders while targeting an interpretable causal estimand. The inclusion of causal analysis highlights the distinction between strong predictive accuracy and weaker or heterogeneous causal effects in observational economic data.

This folder contains the full modeling pipeline, saved evaluation metrics, figures, and supporting scripts used in the Sprint 3 technical report. Together, these materials provide a complete and reproducible record of the modeling and evaluation process.
# Sprint 3: Modeling and Causal Analysis

This sprint implements predictive and causal machine learning models, including Ridge regression, decision trees, Random Forests, and Double Machine Learning.

