# Breast Cancer Detection — Machine Learning Application

Summary
-------
Example project for breast cancer detection using machine learning techniques. It includes data exploration (EDA), preprocessing (outlier handling, coding), model selection through cross-validation, and evaluation with classification metrics.

Repository Contents
-------------------------
- `CODIGO_TA_IAipynb.ipynb` — Main notebook containing the entire workflow: data reading, EDA, preprocessing, pipeline definition, evaluation, and reporting.
- `data_BC.csv` — Expected dataset (Breast Cancer). It must be placed in the same folder as the notebook.
- `README.md` — This document.

Requirements
----------
- Python 3.8+
- Main packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn

Quick Installation
------------------
1. Create a virtual environment (recommended):
- python -m venv .venv
- Windows: .venv\Scripts\activate
- macOS/Linux: source .venv/bin/activate
2. Install dependencies:
- pip install pandas numpy matplotlib seaborn scikit-learn
3. Open the notebook:
- jupyter notebook CODIGO_TA_IAipynb.ipynb
- or use VSCode with the Notebooks extension.

Usage
---
The notebook is organized into sections:
1. Importing libraries and utilities (functions for EDA and preprocessing).
2. Loading the `data_BC.csv` file and initial review.
3. Visualization (boxplots, histograms, correlation matrix, bar charts).
4. Preprocessing (target coding, outlier handling, and scaling).
5. Defining pipelines and cross-validation.
6. Retraining the best model and evaluating it with a test suite (confusion matrix, classification report).

Important Notes
-----------------
- The notebook includes reusable functions: `show_uniques`, `handle_outliers`, `make_boxplot`, `encode_categorical_column`, `show_bar_plots`, `show_correlation_matrix`, `see_histogram`, among others. Review the initial cells to understand their parameters and usage.
- Ensure that the `data_BC.csv` file contains the semicolon `;` if applicable (as in the notebook), or adjust the reading in the load cell.

Credits
--------
- Original notebook development and authorship: Piero Olivas
- Adaptations and documentation: [local project]
