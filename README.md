# Textile Fiber Material Identification Using FTIR Spectroscopy

## Project Overview

This project focuses on identifying textile fiber materials using Fourier Transform Infrared (FTIR) spectroscopy data and Machine Learning.

The objective is to classify textile fibers into 10 different material types based on their spectral characteristics using Logistic Regression. The project includes data preprocessing, exploratory data analysis (EDA), dimensionality reduction, model training, evaluation, and hyperparameter tuning.

## Dataset Description

The dataset contains FTIR spectral measurements of different textile fiber materials.

- **Total observations:** 160 spectra
- **Number of fiber types:** 10
- **Spectral features:** 3,451
- **Unique physical samples:** 137
- **Missing values:** 0
- **Exact duplicate records:** 0

### Fiber Categories

1. Acrylic
2. Aramid
3. Cellulose
4. Cellulose acetate
5. Modacrylic
6. Polyamide
7. Polyester
8. Polyolefin
9. Protein
10. Regenerated cellulose

### Dataset Source

The dataset was obtained from the Mendeley Data collection containing textile fiber FTIR spectral measurements.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Loading and Inspection
- Loaded the preprocessed FTIR spectral dataset.
- Examined dataset dimensions, data types, and statistical summaries.
- Checked missing values and duplicate records.

### 2. Data Preprocessing
- Selected spectral wavelengths as model features.
- Used the fiber `Type` column as the target variable.
- Excluded metadata columns from model training.
- Used `Sample_ID` for group-based data splitting to prevent data leakage from repeated measurements.

### 3. Exploratory Data Analysis (EDA)

Performed visual analysis using:

- Fiber type distribution
- Average FTIR spectra by fiber type
- Spectral intensity heatmaps
- PCA scatter plot
- Boxplots of selected spectral features
- Correlation heatmap
- Violin plot
- PCA explained variance analysis
- Unique physical sample distribution
- Origin versus fiber type analysis

### 4. Model Building

**Algorithm:** Logistic Regression

- Applied StandardScaler for feature scaling.
- Used class weighting to address class imbalance.
- Applied group-based train-test splitting.
- Evaluated the model using classification metrics.

### 5. Model Evaluation

The original Logistic Regression model achieved:

| Metric | Result |
|---|---:|
| Test Accuracy | 96.67% |
| Correct Predictions | 29 / 30 |
| Mean CV Accuracy | 95.38% |
| Mean CV Macro F1-score | 94.18% |

Cross-validation was performed using 4-fold Stratified Group Cross-Validation on the training data.

### 6. Hyperparameter Tuning

RandomizedSearchCV was used to identify suitable Logistic Regression hyperparameters.

**Best Parameters:**

- C: 10
- Class Weight: balanced
- Maximum Iterations: 1000
- Solver: lbfgs

**Best Cross-Validation Macro F1-score:** 95.70%

The tuned model was also evaluated on the independent test set. It achieved 93.33% test accuracy (28 out of 30 observations).

## Key Findings

- FTIR spectral characteristics provide useful information for distinguishing textile fiber materials.
- Several fiber types show distinct spectral patterns, although some overlap exists.
- The dataset has an imbalanced class distribution.
- Group-based evaluation helps prevent repeated spectra from the same physical sample from appearing in both training and validation sets.
- Hyperparameter tuning did not improve test accuracy compared with the original Logistic Regression model.

## Project Structure

```text
Textile-Fiber-Material-Identification/
│
├── dataset/
│   └── 05_feature_matrix_preprocessed_als_snv.csv
│
├── Logistic(Textile Fiber).ipynb
│
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone [https://github.com/Rajratna777/Textile-Fiber-Material-Identification](https://github.com/Rajratna777/Textile-Fiber-Material-Identification)
```

2. Navigate to the project directory:

```bash
cd Textile-Fiber-Material-Identification
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Logistic(Textile Fiber).ipynb` and run the notebook cells.

## Limitations

- The dataset contains only 160 spectra, which limits the amount of training data.
- Some fiber categories have very few physical samples.
- Further evaluation using larger and independent datasets is needed to assess generalizability.

## Conclusion

This project demonstrates the application of Machine Learning to textile fiber identification using FTIR spectral data. Logistic Regression achieved promising classification performance, supported by group-aware validation and hyperparameter tuning.

The project highlights how spectral analysis and Machine Learning can support material identification and classification.

## Author

**Rajratna Dongargaonkar**
