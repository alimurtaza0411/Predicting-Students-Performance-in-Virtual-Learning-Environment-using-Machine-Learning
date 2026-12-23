# Predicting Students' Academic Performance in a Virtual Learning Environment

Code for the paper **"Predicting Students' Academic Performance in Virtual Learning Environment Using Machine Learning"**, published at IEEE ICPC2T 2022 ([DOI 10.1109/ICPC2T53885.2022.9777008](https://doi.org/10.1109/ICPC2T53885.2022.9777008)).

The model predicts an online student's final result (Distinction, Pass, Fail or Withdrawn) from demographic and engagement data in the **Open University Learning Analytics Dataset (OULAD)**.

## What's here
- The pipeline joins OULAD's student, registration, assessment and click-stream tables into one table. Its key engagement feature is total VLE clicks per student.
- It selects features with univariate scores, tree importances and correlation analysis.
- It compares Decision Tree, Random Forest, Gradient Boosting and KNN classifiers twice: on demographic features only, and with VLE engagement features added.

## Main finding
Engagement data lifted every classifier. For example, KNN went from 74.0% to 94.5% accuracy once engagement features were added, and gradient boosting performed best. Demographics alone were not enough to predict outcomes well.

## Files
- `final_code.ipynb`: full pipeline with engagement features
- `final_code_demographic.ipynb`: demographic-only baseline
- `studentInfo.csv`: OULAD student table

## Authors
A. Merchant, N. Shenoy, A. Bharali, Anand Kumar M. (Department of IT, NITK Surathkal)
