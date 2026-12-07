# CellScope ML — single-cell RNA-seq annotation

**Python · Streamlit · scikit-learn · AnnData · pytest**

[Source code](https://github.com/Daniello333/cellscope-ml) · [Installation and usage](https://github.com/Daniello333/cellscope-ml#quick-start--windows--powershell) · [GitHub Actions](https://github.com/Daniello333/cellscope-ml/actions)

CellScope ML is a local application for supervised annotation of known cell types in scRNA-seq datasets. It brings training, evaluation and prediction into a single Python package, command-line interface and Streamlit app.

## Implementation

- CSV and H5AD input with explicit normalization requirements.
- ANOVA-based gene selection and feature scaling fitted on training data only.
- Logistic-regression baseline with donor-disjoint holdout when donor IDs are available.
- Exportable JSON models, prediction probabilities and downloadable reports.
- Automated tests across Windows and Ubuntu with Python 3.11 and 3.12.

## Evaluation

The bundled Kang 2018 reference model covers four predefined immune-cell classes. In one donor-disjoint holdout of 600 cells from two donors, the recorded results were **accuracy 0.995** and **macro F1 0.9947**. The final exported model was subsequently refitted on the complete training set.

These metrics describe an internal split within a single annotated dataset. They do not establish accuracy on unrelated cohorts, platforms or unseen cell types. Synthetic examples are used to exercise the software, not to measure biological performance.

## Research extensions

Earlier modules investigate donor and condition shift, interferon-marker ablation, and approaches to open-set detection. The interactive app deliberately uses a simpler confidence-based `uncertain` flag; it is not a validated unknown-cell classifier.

The repository contains the Python source, UI, tests, sample inputs and selected evaluation outputs. The original large datasets are not included.
