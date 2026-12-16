# One Algorithm, Three Verdicts: Support Vector Machines for Cancer Classification, Digit Recognition, and Housing Price Regression

Research Paper No. 06. Working paper, November 2026.

By Adjimon Kouatonou, MBA, Department of Computer Science, Mercy University. ORCID: https://orcid.org/0009-0005-5500-4919

One algorithm family, the Support Vector Machine (SVM), tested on three problems, with all three verdicts reported honestly.

## Results

- Breast Cancer Wisconsin classification: tuned RBF SVM reached 98.25% test accuracy (112 of 114), F1-score 0.9861. Linear SVM reached 97.37%.
- MNIST handwritten digit recognition: One-versus-the-Rest SVM reached 96.70% accuracy (967 of 1,000), 33 errors.
- California housing price regression: Support Vector Regression with epsilon 0.1 and C=10 reached MAE $90,271, RMSE $124,163 and R-squared -0.0749. The failure is diagnosed in the paper: features were standardized but the target stayed on its raw dollar scale, so an epsilon tube of 0.1 dollars and penalty C of 10 were far too small. This is the scale mismatch.

## Notebooks

- Part 1, breast cancer SVM classification: https://colab.research.google.com/drive/1aJ8z5TlTX-UcOh8zVWbDORJFYSYMsFvU?usp=sharing
- Part 2, MNIST SVM: https://colab.research.google.com/drive/1IoqPLa3V3CEvr4swUzqUrS2evYXf6U4D?usp=sharing
- Part 3, California housing SVR: https://colab.research.google.com/drive/15T44UUTSGZ7Wk3Ynv0aAvRwVQkIJKRuj?usp=sharing

## Read the paper

Permanent record (DOI): https://doi.org/10.5281/zenodo.25168293

LinkedIn Article: https://www.linkedin.com/pulse/one-algorithm-three-verdicts-support-vector-machines-digit-adjimon-j9mwc/

Medium: https://medium.com/@adjimonkouatonou/one-algorithm-three-verdicts-support-vector-machines-for-cancer-classification-digit-5fa4d36848a3

ResearchGate: https://www.researchgate.net/publication/419101704_One_Algorithm_Three_Verdicts_Support_Vector_Machines_for_Cancer_Classification_Digit_Recognition_and_Housing_Price_Regression

All research: https://kadjimonn-cell.github.io/

Keywords: support vector machine, SVM, classification, regression, breast cancer, MNIST, California housing, machine learning, scikit-learn


## Publication details

- Research Paper No. 06, 5 pages (pages 1-5). Paper dated November 2026; first published on Zenodo 30 November 2026 (v1), current version v2 published 13 December 2026.
- Current DOI: https://doi.org/10.5281/zenodo.25168293
- Concept DOI (all versions): https://doi.org/10.5281/zenodo.25059286
- Version 1 DOI: https://doi.org/10.5281/zenodo.25059287
- Academia.edu: https://www.academia.edu/183970608/One_Algorithm_Three_Verdicts_Support_Vector_Machines_for_Cancer_Classification_Digit_Recognition_and_Housing_Price_Regression
- LinkedIn announcement: https://www.linkedin.com/feed/update/urn:li:activity:7536803424114298881/
- Google Scholar profile: https://scholar.google.com/citations?user=yf0qPNsAAAAJ
- ORCID: https://orcid.org/0009-0005-5500-4919
- License: CC BY 4.0 (see LICENSE). Citation metadata: see CITATION.cff.

## Reproducibility note

Part 1 grid search: the grid has 9 parameter combinations (3 C values x 3 gamma values), not 22. A printout of `len(grid_search.cv_results_)` counts the 22 keys of the results dictionary, not the combinations; the correct count is `len(grid_search.cv_results_["params"])` = 9.
