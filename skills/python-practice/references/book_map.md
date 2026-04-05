# Reference Book Map

This file maps topic areas to specific book chapters. When generating problems,
read the relevant chapter(s) to ground your problems in the book's pedagogy and
examples — then create *fresh* problems inspired by the concepts, not copies.

All paths are relative to ``.

## Quick Reference: Which Book for What

| Topic area | Primary book | Also useful |
|---|---|---|
| Python fundamentals, builtins | Efficient Python Tricks Ch 1–2 | Data Science from Scratch Ch 2 |
| NumPy | Python Data Science Handbook Part II | Python for Data Analysis Ch 4, Appendix A |
| pandas core (indexing, dtypes, missing data) | Python for Data Analysis Ch 5–7 | PDSH Part III |
| pandas wrangling (merge, reshape, group) | Python for Data Analysis Ch 8, 10 | PDSH 03.06–03.09 |
| pandas strings | PDSH 03.10 | Efficient Python Tricks Ch 3 |
| pandas time series | Python for Data Analysis Ch 11 | PDSH 03.11 |
| Visualization (matplotlib, seaborn) | PDSH Part IV | Python for Data Analysis Ch 9 |
| Descriptive statistics, distributions | ThinkStats Ch 1–4 | Data Science from Scratch Ch 5 |
| Correlation & regression | ThinkStats Ch 5–6 | DSFS Ch 14–15 |
| Hypothesis testing | ThinkStats Ch 8 | DSFS Ch 7 |
| Estimation & confidence intervals | ThinkStats Ch 9–10 | ThinkStats Ch 14 |
| Survival analysis | ThinkStats Ch 12 | — |
| Time series analysis (stats) | ThinkStats Ch 13 | Python for Data Analysis Ch 11 |
| Linear algebra | DSFS Ch 4 | PDSH Appendix A |
| Probability | DSFS Ch 6 | Bayesian Methods Prologue + Ch 1 |
| Gradient descent & optimization | DSFS Ch 8 | — |
| k-Nearest Neighbors | DSFS Ch 12 | PDSH 05.02 |
| Naive Bayes | DSFS Ch 13 | PDSH 05.05 |
| Linear & logistic regression (ML) | DSFS Ch 14–16 | PDSH 05.06 |
| Decision trees & random forests | DSFS Ch 17 | PDSH 05.08 |
| Neural networks & deep learning | DSFS Ch 18–19 | — |
| Clustering (k-means, etc.) | DSFS Ch 20 | PDSH 05.11 |
| NLP | DSFS Ch 21 | — |
| Network analysis | DSFS Ch 22 | — |
| Recommender systems | DSFS Ch 23 | — |
| Bayesian inference | Bayesian Methods Ch 1–3 | ThinkStats Ch 11 |
| MCMC & probabilistic programming | Bayesian Methods Ch 3–4 | — |
| Loss functions & decision theory | Bayesian Methods Ch 5 | — |
| Priors & multi-armed bandits | Bayesian Methods Ch 6 | — |
| scikit-learn (general ML workflow) | PDSH Part V | Python for Data Analysis Ch 12 |
| PCA & dimensionality reduction | PDSH 05.09 | — |
| Feature engineering | PDSH 05.04 | Efficient Python Tricks Ch 5 |
| Efficient pandas tricks | Efficient Python Tricks Ch 3 | — |
| Efficient Python patterns | Efficient Python Tricks Ch 1–2, 6 | — |

---

## Detailed Chapter Paths

### Python Data Science Handbook (PDSH) — Jake VanderPlas
Path prefix: `PythonDataScienceHandbook/notebooks/`

| Chapter | File | Topic |
|---|---|---|
| Part II: NumPy | 02.01–02.09 | Data types, array basics, ufuncs, aggregates, broadcasting, boolean masking, fancy indexing, sorting, structured arrays |
| Part III: pandas | 03.01–03.12 | Objects, indexing, operations, missing values, hierarchical indexing, concat, merge, groupby, pivot tables, strings, time series, eval/query |
| Part IV: Matplotlib | 04.01–04.15 | Line plots, scatter, error bars, density, histograms, legends, colorbars, subplots, text, customization, 3D, Seaborn |
| Part V: ML | 05.01–05.15 | ML intro, scikit-learn, hyperparams, feature engineering, Naive Bayes, linear regression, SVM, random forests, PCA, manifold learning, k-means, Gaussian mixtures, KDE |

### Python for Data Analysis (pydata) — Wes McKinney
Path prefix: `pydata-book/`

| Chapter | File | Topic |
|---|---|---|
| Ch 4 | ch04.ipynb | NumPy basics, vectorized computation |
| Ch 5 | ch05.ipynb | pandas intro, Series, DataFrame |
| Ch 6 | ch06.ipynb | Data loading (CSV, JSON, SQL, etc.) |
| Ch 7 | ch07.ipynb | Data cleaning, missing data, transformations |
| Ch 8 | ch08.ipynb | Joins, combine, reshape, pivot |
| Ch 9 | ch09.ipynb | Matplotlib, pandas plotting |
| Ch 10 | ch10.ipynb | GroupBy, aggregation, apply, pivot tables |
| Ch 11 | ch11.ipynb | Time series: date ranges, frequencies, resampling, moving windows |
| Ch 12 | ch12.ipynb | statsmodels, scikit-learn intro |
| Ch 13 | ch13.ipynb | Full data analysis examples (USDA food, MovieLens, baby names, elections) |

### ThinkStats — Allen B. Downey
Path prefix: `ThinkStats/nb/`

| Chapter | File | Topic |
|---|---|---|
| Ch 1 | chap01.ipynb | Exploring data, descriptive statistics |
| Ch 2 | chap02.ipynb | Distributions (PMFs, histograms) |
| Ch 3 | chap03.ipynb | CDFs |
| Ch 4 | chap04.ipynb | PDFs, kernel density estimation |
| Ch 5 | chap05.ipynb | Correlation (Pearson, Spearman, covariance) |
| Ch 6 | chap06.ipynb | Regression (simple, multiple, nonlinear) |
| Ch 7 | chap07.ipynb | Comparing distributions (normal, lognormal, Pareto) |
| Ch 8 | chap08.ipynb | Hypothesis testing (permutation, chi-squared, etc.) |
| Ch 9 | chap09.ipynb | Estimation (MLE, bias, MSE) |
| Ch 10 | chap10.ipynb | Confidence intervals (bootstrap, standard error) |
| Ch 11 | chap11.ipynb | Bayesian statistics (updating, conjugate priors) |
| Ch 12 | chap12.ipynb | Survival analysis (Kaplan-Meier, hazard functions) |
| Ch 13 | chap13.ipynb | Time series (autocorrelation, moving average, stationarity) |
| Ch 14 | chap14.ipynb | Analytic methods (central limit theorem, chi-squared) |

### Data Science from Scratch (DSFS) — Joel Grus
Path prefix: `data-science-from-scratch/scratch/`
Note: This book uses pure Python source files (.py), not notebooks.

| Chapter | File | Topic |
|---|---|---|
| Ch 4 | linear_algebra.py | Vectors, matrices, dot products, matrix multiplication |
| Ch 5 | statistics.py | Mean, median, variance, correlation, Simpson's paradox |
| Ch 6 | probability.py | Conditional probability, Bayes' theorem, distributions |
| Ch 7 | inference.py | Hypothesis testing, p-values, confidence intervals, A/B testing |
| Ch 8 | gradient_descent.py | Gradient descent, stochastic/mini-batch variants |
| Ch 12 | k_nearest_neighbors.py | kNN classification, curse of dimensionality |
| Ch 13 | naive_bayes.py | Naive Bayes text classifier |
| Ch 14 | simple_linear_regression.py | From-scratch linear regression |
| Ch 15 | multiple_regression.py | Multiple regression, regularization |
| Ch 16 | logistic_regression.py | Logistic regression, decision boundaries |
| Ch 17 | decision_trees.py | Decision trees, entropy, information gain |
| Ch 18 | neural_networks.py | Perceptrons, backpropagation |
| Ch 20 | clustering.py | k-means, hierarchical clustering |
| Ch 21 | nlp.py | n-grams, topic modeling, word vectors |
| Ch 22 | network_analysis.py | Graphs, betweenness centrality, PageRank |
| Ch 23 | recommender_systems.py | Collaborative filtering, matrix factorization |

### Bayesian Methods for Hackers — Cameron Davidson-Pilon
Path prefix: `Probabilistic-Programming-and-Bayesian-Methods-for-Hackers/`
Note: Multiple implementations exist. Prefer the `Chapter*_PyMC` directories.

| Chapter | Path | Topic |
|---|---|---|
| Prologue | — | Philosophy of Bayesian vs frequentist |
| Ch 1 | Chapter1_Introduction/ | Bayesian framework, prior/posterior/likelihood, text message rate inference |
| Ch 2 | Chapter2_MorePyMC/ | PyMC modeling, cheating detection, Challenger disaster |
| Ch 3 | Chapter3_MCMC/ | MCMC, Metropolis-Hastings, diagnostics, convergence |
| Ch 4 | Chapter4_TheGreatestTheoremNeverTold/ | Law of Large Numbers, Reddit comment ranking |
| Ch 5 | Chapter5_LossFunctions/ | Loss functions, decision theory, financial prediction |
| Ch 6 | Chapter6_Priorities/ | Expert priors, multi-armed bandits, sample size |

### Efficient Python Tricks and Tools — Khuyen Tran
Path prefix: `Efficient_Python_tricks_and_tools_for_data_scientists/`
Note: Content is in Chapter*/ subdirectories as .ipynb files.

| Chapter | Topic areas |
|---|---|
| Ch 1 | Strings, numbers, lists, sets, dicts, functions, classes, datetime, code speed, best practices |
| Ch 2 | collections, itertools, functools, pydash, operator, dataclasses, typing, pathlib |
| Ch 3 | pandas: change values, get values, datetime, transform, create, combine, filter, dtypes, sort, strings, style, testing |
| Ch 4 | NumPy tricks |
| Ch 5 | Feature extraction/engineering, ML tools, NLP, time series, visualization, speed, SQL, Polars |
| Ch 6 | Best practices: tooling, workflow automation, code review, logging, debugging, git |
