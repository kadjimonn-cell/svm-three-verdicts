# One Algorithm, Three Verdicts: Support Vector Machines for Cancer Classification, Digit Recognition, and Housing Price Regression

By Adjimon Kouatonou, Department of Computer Science, Mercy University.

One algorithm family, the Support Vector Machine (SVM), tested on three problems, with all three verdicts reported honestly.

## Results

- Breast Cancer Wisconsin classification: tuned RBF SVM reached 98.25% test accuracy (112 of 114), F1-score 0.9861. Linear SVM reached 97.37%.
- MNIST handwritten digit recognition: One-versus-the-Rest SVM reached 96.70% accuracy (967 of 1,000), 33 errors.
- California housing price regression: Support Vector Regression reached MAE about $90,271 and R² of -0.0749. The failure is diagnosed in the paper: features were standardized but the target stayed on its raw dollar scale, so an epsilon tube of 0.1 dollars and penalty C of 10 were far too small.

## Notebooks

- Part 1, SVM classification: https://colab.research.google.com/drive/1IoqPLa3V3CEvr4swUzqUrS2evYXf6U4D?usp=sharing
- Part 2, MNIST SVM: https://colab.research.google.com/drive/1aJ8z5TlTX-UcOh8zVWbDORJFYSYMsFvU?usp=sharing
- Part 3, California housing SVR: https://colab.research.google.com/drive/15T44UUTSGZ7Wk3Ynv0aAvRwVQkIJKRuj?usp=sharing

## Read the paper

LinkedIn Article: https://www.linkedin.com/pulse/one-algorithm-three-verdicts-support-vector-machines-digit-adjimon-j9mwc/

All research: https://kadjimonn-cell.github.io/

Keywords: support vector machine, SVM, classification, regression, breast cancer, MNIST, California housing, machine learning, scikit-learn
🇺🇸 Permanent record (DOI): https://doi.org/10.5281/zenodo.25059287 🇺🇸
