# Comparing Two Feature Representations of UNSW-NB15 for Network Intrusion Detection: Argus/Bro versus CICFlowMeter

This repository holds the code behind the paper of the same name. The paper asks a fairly narrow question. If you take the same UNSW-NB15 network traffic and describe it with two different flow feature extractors, does a machine learning detector behave the same way on both? The notebook here runs that comparison from start to finish.

## Description

UNSW-NB15 is nearly always studied with one feature set, the Argus and Bro fields that ship with it. A second version, CIC-UNSW-NB15, was built later by running CICFlowMeter over the same packet captures, so the same traffic now exists in two feature representations. This code compares them head to head. It maps both to a shared ten-class label space, drops exact duplicate records before the split so the same flow cannot land in both training and test, and trains four standard classifiers, Logistic Regression, Random Forest, XGBoost, and LightGBM, under the same settings. It then reports per-attack precision and recall, one-vs-rest precision-recall AUC, calibration, a comparison of class weighting against SMOTE oversampling on the rare attacks, and a SHAP breakdown of the feature groups each model leans on. There is no new algorithm here. The point is a clean, leakage-free comparison of the two feature sets.

## Dataset Information

The datasets are not included in this repository. You download them from the original providers:

- Original UNSW-NB15 (Argus/Bro features): https://research.unsw.edu.au/projects/unsw-nb15-dataset
- CIC-UNSW-NB15 (CICFlowMeter features): https://www.unb.ca/cic/datasets/cic-unsw-nb15.html

Four files are needed. From CIC-UNSW-NB15.zip, take Data.csv and Label.csv, and ignore CICFlowMeter_out.csv, which is the large raw dump the notebook never touches. From the original UNSW-NB15 files, take UNSW_NB15_training-set.csv and UNSW_NB15_testing-set.csv. Each dataset comes with its own license from the provider, so read and follow those terms, and do not commit the data itself to a fork.

## Code Information

Everything lives in one Jupyter notebook, UNSW_NB15_feature_extractor_study.ipynb, and it reads top to bottom. The first cell is where you set the data paths and the run options. The cells after it are grouped by stage: loading and cleaning the data, splitting into train and test, fitting the four models, scoring them, checking calibration, comparing the two ways of handling imbalance, running the SHAP attribution, and finally the balanced attack-versus-benign comparison. As it runs, every table and figure from the paper is written into a results folder.

## Usage Instructions

The notebook was written for Google Colab. Put the four data files in a Google Drive folder and set BASE in the first cell to point at that folder. If you would rather not unzip anything, leave CIC-UNSW-NB15.zip in the same folder and the notebook will pull Data.csv and Label.csv straight out of it. To run it somewhere other than Colab, comment out the Drive mount cell and point BASE at a local folder instead.

One flag controls how long the run takes. With QUICK set to True the notebook works on a small subsample and finishes in a few minutes, which is useful for checking that everything is wired up. With QUICK set to False it does the full run behind the paper, which takes roughly thirty to sixty minutes on a high-memory Colab session. The work is all on the CPU, so a high-memory CPU session is as good as a GPU one. The seed is fixed at 42 throughout, so a full run reproduces the numbers and figures in the paper.

## Requirements

scikit-learn, XGBoost, LightGBM, imbalanced-learn, SHAP, pandas, numpy, and matplotlib. Colab already has most of these, and the rest install with pip inside the notebook.

## Methodology

The pipeline runs in this order:

1. Rename the original Normal label to Benign so both versions share one ten-class target, and drop the id and binary-label columns.
2. Remove exact duplicate rows in each version before any split, so an identical flow cannot appear in both training and test.
3. Split 70/30 with stratification and the fixed seed, and use repeated stratified k-fold cross-validation on the training part.
4. One-hot encode the categorical fields in the original version and standardize the numeric inputs for the linear model, all fit inside the folds.
5. Train Logistic Regression, Random Forest, XGBoost, and LightGBM with fixed settings.
6. Score with macro-averaged F1, per-class precision, recall, and F1, one-vs-rest precision-recall AUC, and confusion matrices.
7. Check calibration with the multiclass Brier score and the expected calibration error.
8. Compare inverse-frequency class weighting against SMOTE oversampling on the rare attacks.
9. Compute SHAP values for XGBoost on each version and roll the features up into conceptual groups.
10. Reduce the task to attack versus benign, downsample benign to a one-to-one ratio, and compare again.

## Citation

If you build on this, please cite the paper. I will add the full citation here once it is published. The archived version of this code has a DOI on Zenodo: https://doi.org/10.5281/zenodo.21261164.

## License

MIT. The full text is in the LICENSE file.
