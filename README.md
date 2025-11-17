# Housing Data — Feature Engineering (Assignment)

**Project**: Housing Data Feature Engineering

**Author / Student ID**: 2025EM1100498

**Notebook**: `feature-engineering-code.ipynb`


**Overview**

This repository contains a feature engineering workflow applied to a housing dataset (house prices). The primary goal is to explore the dataset, clean and impute missing values, create new features, perform outlier analysis, scale and encode variables, and apply dimensionality reduction (PCA). The notebook documents steps, visualizations, and answers specific assignment questions about correlations and PCA loadings for a randomized student-specific feature.


**What is included**

- `feature-engineering-code.ipynb` — Main Jupyter notebook implementing the full workflow: data loading, missing-value analysis, feature creation, outlier detection, scaling & encoding, PCA, and basic text feature encoding.
- `README.md` — This file (project summary and usage).


**Key Steps in Notebook**

- Data loading and inspection (`pandas`): `housing_df` is read from `train.csv` in the working directory.
- Generate a deterministic random feature unique to the student: `student_random_feature` (seed tied to `2025EM1100498`).
- Identify numerical, categorical, and datetime features (manual classification to handle numeric-coded categories).
- Visualize missingness and drop columns with >40% missing values.
- Impute missing values: median for numerical, `None` for specific categorical columns, mode for remaining categoricals.
- Create derived features: `TotalPorchSF`, `TotalBath`, `AgeOfHouse`, `YearsSinceRemodel`, `IsRecentlyRemodeled`, `SeasonSold`, `DecadeBuilt`, `WasSoldInSameYearAsRemodel`, and the student random feature.
- Outlier detection using the IQR method and reporting of columns with >1% outliers.
- Feature scaling (`StandardScaler`) for numerical variables and one-hot encoding for categoricals.
- Power transformation (`PowerTransformer`) for selected skewed variables and visual comparison before/after.
- Correlation analysis and investigation of the top 3 features correlated with the random feature.
- PCA on the processed feature set and inspection of component loadings to answer whether the random feature loads significantly on any principal component.
- Simple text-based encoding: combining textual descriptors, cleaning them, and applying `CountVectorizer` to create up to 50 textual features.


**Dependencies**

Install requirements (recommended in a virtualenv):

```powershell
python -m venv venv
venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scikit-learn
```

Minimum packages used by the notebook:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

If you prefer, install all at once:

```powershell
pip install pandas numpy matplotlib seaborn scikit-learn
```


**Data**

- The notebook expects a CSV file named `train.csv` in the working directory. This is the standard housing dataset used for feature-engineering exercises (the notebook assumes columns such as `SalePrice`, `YearBuilt`, `MoSold`, `Neighborhood`, etc.).

If your `train.csv` is located elsewhere, either move it to the notebook folder or update the path in the cell where `pd.read_csv('train.csv')` is called.


**How to run**

- Open the project folder in VS Code or JupyterLab.
- Ensure dependencies are installed (see above).
- Launch Jupyter and open `feature-engineering-code.ipynb`.

Example (PowerShell):

```powershell
# from repository root
python -m venv venv
venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter lab
# or
jupyter notebook
```

Then open `feature-engineering-code.ipynb` and run the cells sequentially.


**Reproducibility notes**

- The `student_random_feature` uses a deterministic numpy seed derived from the student ID to ensure reproducible randomness.
- If you change the seed or the random generation logic, correlations with the random feature will change accordingly.


**Expected outputs & artifacts**

- Visualizations: missing value bar chart, histograms/transform plots, correlation heatmap, boxplots, scatterplots, and PCA output.
- `housing_fe_processed` and `housing_fe_processed_pca` DataFrames are created within the notebook for downstream analyses or modeling.
- The notebook prints summary statistics and findings (e.g., top correlated features, PCA loadings).


**Notes & Suggestions**

- Before applying PCA, confirm that `SalePrice` (the target) is excluded from predictor sets unless you intentionally want to include it for exploratory reasons.
- For larger datasets, consider saving intermediate processed datasets to disk (e.g., parquet) to avoid re-running heavy preprocessing.
- Consider persisting the fitted `StandardScaler` and `PowerTransformer` objects with `joblib`/`pickle` if you plan to reuse them for modeling.
- The notebook currently uses `pd.get_dummies()` for categorical encoding; for very high-cardinality features, consider `target encoding` or `feature hashing`.


**Possible Next Steps / Enhancements**

- Add automated unit tests for preprocessing steps (e.g., validate no missing values remain, types are correct).
- Integrate cross-validation and a supervised model pipeline to evaluate features.
- Add a small CLI or Python script to run the full preprocessing non-interactively and save outputs.
- Improve text encoding (TF-IDF, embeddings) and tune `max_features` for `CountVectorizer`.


**Contact / Attribution**

- Student: 2025EM1100498
- Assignment: Feature Engineering for Housing Data


**License**

This repository is for academic use (assignment). No license included; adapt as needed.
