[DS471_README.md](https://github.com/user-attachments/files/35641043/DS471_README.md)
# DS471 — Breast Cancer Classification

Classification project using the UCI Breast Cancer Wisconsin (Diagnostic) dataset (ID 17). Includes EDA, stratified train/validation/test split, Logistic Regression, Random Forest, Neural Network, cross-validation, loss/accuracy curves, confusion matrices and ROC-AUC comparison.

## Run
Open `DS471_Breast_Cancer_Classification.ipynb` in Google Colab, and choose **Runtime → Run all**. For direct UCI loading, install `ucimlrepo` by uncommenting the optional pip line. If unavailable, the notebook uses the matching scikit-learn bundled copy.

## Results
Run the notebook to generate `model_comparison.csv` and figures. 

## Dataset citation
Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

Educational research only; not for medical diagnosis.
