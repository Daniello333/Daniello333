# PRM target-list planning from DIA proteomics

**MSc research · R · LC–MS/MS · DIA-NN · iRT**

[Source code](https://github.com/Daniello333/prm-targeted-proteomics) · [Results and figures](https://github.com/Daniello333/prm-targeted-proteomics#selected-results)

This project addresses peptide and precursor selection for parallel reaction monitoring (PRM). The analysis covered a panel of **741 human proteins** and combined sequence-based filters with experimental evidence from DIA-NN.

## Analysis workflow

1. Prepare the reference FASTA, compare trypsin/Lys-C digestion settings and identify protein-specific peptides.
2. Integrate DIA identification evidence, peptide quality criteria and fragment-ion scores.
3. Assemble baseline Top 2 and Top 3 peptide–precursor lists.
4. Assess chromatographic crowding and propose substitutions within a protein.
5. Transfer retention times between 60- and 30-minute gradients using iRT and extend the candidate lists.

## Results

| Metric | Baseline | Extended |
| --- | ---: | ---: |
| Proteins covered | 596 | 609 |
| Top 2 peptides | 1,087 | 1,129 |
| Top 3 peptides | 1,493 | 1,563 |

The extended lists add candidate coverage for **13 proteins**. Among the extended Top 3 peptides, **32** used predicted 30-minute retention times because they had been observed only in 60-minute data.

Within-data retention-time transfer on 4,033 shared peptides yielded **MAE 0.333 min**, **RMSE 0.424 min**, **95th-percentile absolute error 0.894 min** and **R² 0.997**.

## Reproducibility and scope

The repository includes all five R analysis scripts, selected summary tables, figures and expected input filenames. Reproducing the full pipeline requires the corresponding FASTA, target-panel spreadsheet and four DIA-NN Parquet reports, which are not distributed.

The resulting lists are candidates for method development, rather than experimentally validated scheduled-PRM assays. Instrument review and validation in Skyline remain necessary.
