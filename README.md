# Auditing Gene–Expression Pairing in Small Language Models for Pathway Ranking

This repository contains the analysis code, archived model scores, and supplementary materials for the ICMLC 2027 submission.

| File | Contents |
| --- | --- |
| [Original analysis code](ICMLC_2027_Original_Analysis_Code.zip) | Source scripts, configuration and setup notes for the main and independent analyses. This code-only package omits datasets and saved scores; use the full archives below to reproduce the results. |
| [Main reproducibility archive](ICMLC_2027_Submission_Reproducibility.zip) | Original analysis and scoring code, frozen inputs, processed expression data, and saved model scores for the four-study analysis. |
| [Independent replication archive](GSE239996_External_Validation.zip) | Original code, inputs, saved scores, and results for the held-out GSE239996 cohort. |
| [Supplementary material](ICMLC_2027_Final_Supplementary_Material.pdf) | Figures S1–S13 and Tables S1–S2. |

## Reproduce the results from saved scores

Unzip the main archive into its own directory. Follow `REPRODUCE_FINAL.md` for environment setup and run `bash reproduce_from_scores.sh` from that directory. The files `prepare_de.py`, `benchmark.py`, and the scripts in `factorial/` and `robust/` contain the original analysis and scoring code.

Unzip the independent replication into a separate directory. Follow its `README.md` and run `python work/factorial/analyse_heldout.py` from the archive root. The saved-score workflow does not require rerunning the language models.
