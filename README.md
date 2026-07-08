# Comparing Two Feature Representations of UNSW-NB15

Code for the paper *Comparing Two Feature Representations of UNSW-NB15 for Network Intrusion Detection: Argus/Bro versus CICFlowMeter*.

The notebook takes the same UNSW-NB15 network traffic in two forms, the original Argus/Bro feature set that ships with the dataset and the CICFlowMeter feature set released as CIC-UNSW-NB15, and compares them as inputs to a classifier. It cleans both to a shared ten-class label space, removes exact duplicate records before splitting, and trains four standard models, Logistic Regression, Random Forest, XGBoost, and LightGBM, under the same conditions. It reports per-attack precision and recall, one-vs-rest precision-recall AUC, calibration, a comparison of class weighting against SMOTE oversampling on the rare attacks, and a SHAP breakdown of which feature groups each model relies on. No new algorithm is introduced. The point is a controlled, leakage-safe comparison of the two representations.

## Data

The datasets are not included in this repository. Download them from the original sources:

- Original UNSW-NB15 (Argus/Bro features): https://research.unsw.edu.au/projects/unsw-nb15-dataset
- CIC-UNSW-NB15 (CICFlowMeter features): https://www.unb.ca/cic/datasets/cic-unsw-nb15.html

You need four files:

- `Data.csv` and `Label.csv` from `CIC-UNSW-NB15.zip`. You can skip `CICFlowMeter_out.csv`, which is the large raw packet dump the notebook does not use.
- `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv` from the original UNSW-NB15 CSV files.

Each dataset carries its own license and usage terms from the provider. Read and follow those terms. Do not commit the data files to a fork of this repository.

## Setup and running

The notebook is written for Google Colab. Put the four files in a Google Drive folder, then set `BASE` in the configuration cell to that folder. If you keep `CIC-UNSW-NB15.zip` in the same folder, the notebook can read `Data.csv` and `Label.csv` straight from the zip instead. To run outside Colab, comment out the Drive mount cell and point `BASE` at a local folder.

The `QUICK` flag controls the run. `QUICK = True` runs a small subsample in a few minutes to check that the pipeline works end to end. `QUICK = False` is the full run behind the paper. On a high-RAM Colab runtime the full run takes roughly 30 to 60 minutes. The models are CPU-bound, so a high-RAM CPU runtime works as well as a GPU one.

Every step uses a fixed random seed of 42. With `QUICK = False`, a full run reproduces the tables and figures reported in the paper.

## Requirements

scikit-learn, XGBoost, LightGBM, imbalanced-learn, SHAP, pandas, numpy, and matplotlib. On Colab these are already present or install with pip inside the notebook.

## Outputs

The notebook writes every table and figure to a `results/` folder: the class counts, the four-model comparison, the per-class metrics for XGBoost, the calibration values and reliability curves, the class-weighting against oversampling contrast, and the SHAP feature-group figure. A cell at the end zips `results/` so you can download it or copy it to Drive.

## Citation

If you use this code, please cite the paper. A full citation will be added here once the paper is published.

## License

Released under the MIT License. See the `LICENSE` file.
