# Salmon Weight Estimation

**Estimating salmon weight from images and bounding-box measurements.**

An end-to-end notebook covering data cleaning, exploratory analysis, feature engineering and a
comparison of four regression models on 675 labelled records.

## What the notebook covers

- Cleaning and fixing weight entries, outlier and missing-value analysis
- Rule-based imputation of missing gender values from color and weight
- Derived features: `fish_area` and `aspect_ratio` from the bounding box
- Feature importance: `fish_area` (0.51) and bounding-box height (0.31) matter most
- XGBoost, Random Forest, SVR and a DenseNet121 CNN trained on the images

## Results

| Model | MSE | MAE | R² |
|---|---|---|---|
| XGBoost | 0.0059 | 0.0172 | 0.9990 |
| Random Forest | 0.0173 | 0.0751 | 0.9970 |
| SVR | 2.1956 | 0.7386 | 0.6221 |
| CNN (DenseNet121) | 29.7716 | 4.7549 | -4.1244 |

**Read these with care.** An R² near 1.0 from raw pixels on a random split is unusually high and
may mean that near-identical images of the same fish appear in both train and test sets. A split
grouped by individual fish is needed to confirm it. The CNN did not converge in 10 epochs.

## Files

- `thefish.ipynb`: full notebook
- `thefish.html`: rendered version, readable without Jupyter

The source images and spreadsheet are not included, so the notebook cannot be re-run as is.

## Tech stack

Python · pandas · OpenCV · scikit-learn · XGBoost · TensorFlow/Keras · Plotly

## Author

**Tessa Nejla Ayvazoglu** · Waterloo, ON
[LinkedIn](https://linkedin.com/in/tessa-nejla-ayvazoglu) · [GitHub](https://github.com/TessaAyv79)
