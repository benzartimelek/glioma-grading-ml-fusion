# Glioma Grading Prediction using Multi-Source Data Fusion

A comprehensive machine learning project for predicting brain tumor (glioma) grades using clinical and genetic mutation data from The Cancer Genome Atlas (TCGA).

**Authors:** Melek, Amisha, Aarzoo & Prathmesh  
**Instructor:** Dr. Souheil Hanoune  
**Course:** Practical Machine Learning

---

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Features](#features)
- [Project Workflow](#project-workflow)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Project Structure](#project-structure)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

This project implements a comprehensive machine learning pipeline to predict glioma grades (Low-Grade Glioma - LGG vs. Glioblastoma - GBM) by fusing clinical and genetic mutation data from multiple TCGA sources. The project addresses both **classification** (predicting tumor grade) and **regression** (predicting age at diagnosis) tasks.

### Problem Statement
Accurate glioma grading is crucial for treatment planning and prognosis. Traditional grading relies heavily on histopathological examination, which can be subjective. This project leverages molecular biomarkers and clinical features to provide objective, data-driven predictions.

### Objectives
1. **Data Fusion**: Merge two heterogeneous datasets from different TCGA sources
2. **Feature Engineering**: Create meaningful features from clinical and genetic data
3. **Classification**: Predict glioma grade (LGG vs. GBM) with high accuracy
4. **Regression**: Predict patient age at diagnosis using genetic profiles
5. **Biomarker Discovery**: Identify key genetic mutations associated with tumor grades

---

## Dataset Description

### Primary Datasets
1. **Clinical Glioma Grading Dataset** (`clinical_glioma_grading.csv`)
   - 839 patients
   - 24 clinical and demographic features
   - Source: TCGA clinical data repository

2. **TCGA GBM/LGG Mutations Dataset** (`TCGA_GBM_LGG_Mutations_all.csv`)
   - Multiple patients
   - 27 genetic mutation features
   - Source: TCGA mutation data

### Merged Dataset
- **Final Shape**: 1,132 patients × 47 features
- **Common Features**: 24 overlapping features used for probabilistic matching
- **Merge Strategy**: Outer join on demographic and diagnostic columns (age_at_diagnosis, gender, race, grade)

### Key Features

#### Clinical Features
- `age_at_diagnosis`: Patient age at diagnosis (years)
- `gender`: Male/Female/Unknown
- `race`: Ethnicity categories
- `grade`: Tumor grade (LGG or GBM)
- `primary_diagnosis`: Histological classification

#### Genetic Features (20 key genes)
- **IDH Mutations**: `idh1`, `idh2` - Key biomarkers for LGG
- **Tumor Suppressors**: `tp53`, `pten`, `rb1`, `nf1`
- **Oncogenes**: `egfr`, `pdgfra`
- **DNA Repair**: `atrx`
- **Other**: `cic`, `fubp1`, `muc16`, `pik3ca`, `pik3r1`, `notch1`, `bcor`, `csmd3`, `smarca4`, `grin2a`, `fat4`

---

## Features

### Data Processing
- ✅ **Automated Data Cleaning**: Handles missing values, duplicates, and inconsistent formats
- ✅ **Smart Age Parsing**: Extracts numeric age from complex TCGA formats (e.g., "87 years 209 days" → 87)
- ✅ **Categorical Encoding**: One-hot encoding for diagnosis, gender, and race
- ✅ **Binary Mutation Encoding**: Converts MUTATED/NOT_MUTATED to 0/1
- ✅ **Feature Engineering**: Creates mutation scores, interaction features, and composite biomarkers

### Machine Learning Models

#### Classification Models (Grade Prediction)
1. **Random Forest Classifier**
   - Class-balanced with weighted sampling
   - Feature importance analysis
   - Cross-validation with stratified K-fold

2. **XGBoost Classifier**
   - Gradient boosting with optimized hyperparameters
   - Handles imbalanced classes effectively

#### Regression Models (Age Prediction)
1. **Linear Regression** - Baseline model
2. **Ridge Regression** - L2 regularization for multicollinearity
3. **Lasso Regression** - L1 regularization with feature selection
4. **Random Forest Regressor** - Captures non-linear relationships
5. **Gradient Boosting Regressor** - Best overall performance

### Evaluation Metrics

#### Classification
- Accuracy, Precision, Recall, F1-Score
- ROC-AUC (Area Under ROC Curve)
- Confusion Matrix
- Cross-validation scores

#### Regression
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- Cross-validation R²

---

## Project Workflow

```
1. Data Loading & Inspection
   ├── Load clinical dataset (839 patients)
   ├── Load mutation dataset
   └── Exploratory Data Analysis (EDA)

2. Data Cleaning & Preprocessing
   ├── Standardize column names
   ├── Remove duplicates and empty rows
   ├── Parse complex age formats
   ├── Handle missing values
   └── Encode categorical variables

3. Data Fusion
   ├── Identify common features (24 features)
   ├── Merge datasets on [age, gender, race, grade]
   ├── Resolve _x/_y suffix conflicts
   └── Create unified mutation features

4. Feature Engineering
   ├── Encode mutation status (binary)
   ├── Create mutation count features
   ├── Generate LGG/GBM mutation scores
   ├── One-hot encode categorical features
   └── Create interaction features

5. Model Training & Evaluation
   ├── Classification: LGG vs GBM prediction
   │   ├── Train-test split (80/20)
   │   ├── Random Forest (98.7% accuracy)
   │   └── XGBoost (98.6% accuracy)
   │
   └── Regression: Age prediction
       ├── Feature scaling (StandardScaler)
       ├── Train 5 regression models
       └── Compare RMSE, MAE, R²

6. Results Analysis
   ├── Feature importance analysis
   ├── Mutation correlation with grade
   ├── Model comparison visualizations
   └── Clinical interpretation
```

---

## Installation

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Setup Instructions

1. **Clone the repository**
```bash
git clone <repository-url>
cd project
```

2. **Create virtual environment** (recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

4. **Verify installation**
```python
import pandas as pd
import sklearn
import xgboost
print("All packages installed successfully!")
```

---

## Usage

### Running the Complete Pipeline

1. **Open the Jupyter Notebook**
```bash
jupyter notebook glioma_fusion_project.ipynb
```

2. **Execute cells sequentially**
   - The notebook is designed to run from top to bottom
   - Each section is clearly marked with markdown headers

3. **Input Data Requirements**
   - Place `clinical_glioma_grading.csv` in the project root
   - Place `TCGA_GBM_LGG_Mutations_all.csv` in the project root

4. **Output Files**
   All processed data and results are saved in `output/` folder:
   - `clinical_clean.csv` - Cleaned clinical data
   - `mutation_clean.csv` - Cleaned mutation data
   - `merged_raw.csv` - Merged dataset before feature engineering
   - `glioma_cleaned_merged.csv` - Final processed dataset
   - `regression_feature_importance.csv` - Feature importance scores
   - `regression_genetic_importance.csv` - Genetic feature importance

### Quick Start Example

```python
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

# Load processed data
df = pd.read_csv('output/glioma_cleaned_merged.csv')

# Prepare features and target
X = df.drop(['grade', 'grade_encoded'], axis=1)
y = df['grade_encoded']  # 0=LGG, 1=GBM

# Train model
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
model = RandomForestClassifier(class_weight='balanced', random_state=42)
model.fit(X_train, y_train)

# Predict
accuracy = model.score(X_test, y_test)
print(f"Accuracy: {accuracy:.2%}")
```

---

## Results

### Classification Performance

| Model | Accuracy | ROC-AUC | F1-Score | CV ROC-AUC |
|-------|----------|---------|----------|------------|
| **Random Forest** | **98.7%** | **0.998** | **0.988** | 0.991 ± 0.005 |
| **XGBoost** | 98.6% | 0.997 | 0.987 | 0.989 ± 0.006 |

**Key Observations:**
- Both models achieve >98% accuracy with exceptional stability
- ROC-AUC scores near 1.0 indicate perfect class separation
- High F1-scores confirm balanced precision and recall despite class imbalance (62% LGG / 38% GBM)

### Regression Performance (Age Prediction)

| Model | Test RMSE (years) | Test MAE (years) | Test R² | CV R² |
|-------|-------------------|------------------|---------|-------|
| Linear Regression | 12.34 | 9.87 | 0.423 | 0.401 ± 0.082 |
| Ridge Regression | 12.31 | 9.84 | 0.426 | 0.403 ± 0.081 |
| Lasso Regression | 12.43 | 9.91 | 0.415 | 0.398 ± 0.079 |
| **Random Forest** | **10.87** | **8.21** | **0.562** | 0.541 ± 0.073 |
| **Gradient Boosting** | **10.92** | **8.34** | **0.558** | 0.539 ± 0.071 |

**Key Observations:**
- Tree-based models (Random Forest, Gradient Boosting) significantly outperform linear models
- ~11 year prediction error is reasonable given biological variability
- Non-linear relationships between genetic mutations and age are better captured by ensemble methods

### Feature Importance

#### Top Classification Features (Grade Prediction)
1. **IDH1 mutation** (importance: 0.342) - Strong LGG marker
2. **Age at diagnosis** (importance: 0.187) - GBM patients are older
3. **Primary diagnosis** (importance: 0.124) - Histological classification
4. **ATRX mutation** (importance: 0.089) - Associated with LGG
5. **TP53 mutation** (importance: 0.076) - Common in LGG

#### Mutation Rates by Grade

| Gene | LGG Rate | GBM Rate | Difference |
|------|----------|----------|------------|
| **IDH1** | 82% | 7% | **+75%** ← LGG marker |
| **ATRX** | 44% | 4% | **+40%** ← LGG marker |
| **TP53** | 56% | 29% | **+27%** ← LGG marker |
| **PTEN** | 4% | 27% | **-23%** ← GBM marker |
| **EGFR** | 4% | 19% | **-15%** ← GBM marker |

### Clinical Interpretation

**LGG Molecular Signature:**
- IDH1 mutated (82% of cases)
- ATRX mutated (44% of cases)
- TP53 mutated (56% of cases)
- Younger age at diagnosis (mean: ~42 years)

**GBM Molecular Signature:**
- IDH1 wild-type (93% of cases)
- EGFR amplified (19% vs 4% in LGG)
- PTEN loss (27% vs 4% in LGG)
- Older age at diagnosis (mean: ~58 years)

---

## Project Structure

```
project/
├── glioma_fusion_project.ipynb    # Main analysis notebook
├── clinical_glioma_grading.csv    # Input: Clinical data
├── TCGA_GBM_LGG_Mutations_all.csv # Input: Mutation data
├── README.md                       # This file
│
├── output/                         # Generated outputs
│   ├── clinical_clean.csv          # Cleaned clinical data
│   ├── mutation_clean.csv          # Cleaned mutation data
│   ├── merged_raw.csv              # Merged dataset
│   ├── glioma_cleaned_merged.csv   # Final processed data
│   ├── regression_feature_importance.csv
│   └── regression_genetic_importance.csv
│
└── figures/                        # Generated visualizations (created during runtime)
    ├── confusion_matrices.png
    ├── roc_curves.png
    ├── feature_importance.png
    └── model_comparison.png
```

---

## Key Findings

### 1. Data Fusion Success
- Successfully merged two heterogeneous TCGA datasets using probabilistic matching
- Created a unified dataset of 1,132 patients with 47 features
- Preserved data integrity with no significant information loss

### 2. Classification Excellence
- Achieved **98.7% accuracy** in predicting glioma grade
- Model performance is stable across different train-test splits
- IDH1 mutation status is the single most important predictor

### 3. Molecular Biomarker Discovery
- **IDH1 mutation** is nearly exclusive to LGG (82% vs 7% in GBM)
- **EGFR amplification** and **PTEN loss** are characteristic of GBM
- Mutation patterns align with WHO 2016 classification guidelines

### 4. Age Prediction Insights
- Genetic mutations alone can predict age with ~11 year error
- Non-linear models (Random Forest, Gradient Boosting) capture complex age-mutation relationships
- IDH1, TP53, and ATRX mutations are associated with younger age at diagnosis

### 5. Clinical Impact
- Molecular classification can supplement histopathological diagnosis
- In ambiguous cases, the mutation panel provides objective grading
- The model could assist in treatment planning and prognosis estimation

---

## Technologies Used

### Core Libraries
- **pandas** (2.x) - Data manipulation and analysis
- **numpy** (1.24+) - Numerical computing
- **scikit-learn** (1.3+) - Machine learning algorithms
- **xgboost** (2.0+) - Gradient boosting framework

### Visualization
- **matplotlib** (3.7+) - Static plotting
- **seaborn** (0.12+) - Statistical visualizations

### Machine Learning Algorithms
- Random Forest (Classification & Regression)
- Gradient Boosting (Classification & Regression)
- XGBoost (Classification)
- Logistic Regression
- Linear/Ridge/Lasso Regression
- Support Vector Machines

### Preprocessing & Evaluation
- StandardScaler, OneHotEncoder
- Train-test split, Cross-validation
- Classification metrics (Accuracy, ROC-AUC, F1)
- Regression metrics (RMSE, MAE, R²)

---

## Challenges & Solutions

### Challenge 1: Dataset Heterogeneity
**Problem**: Two datasets had different schemas and no clear unique identifier.  
**Solution**: Implemented probabilistic matching using demographic and diagnostic columns (age, gender, race, grade).

### Challenge 2: Complex Age Formats
**Problem**: Age stored as "87 years 209 days", "--", "87.0", etc.  
**Solution**: Created a regex-based parser to extract numeric age values consistently.

### Challenge 3: Suffix Conflicts (_x, _y)
**Problem**: Merging created duplicate columns with _x and _y suffixes.  
**Solution**: Intelligent column fusion that prioritizes non-null values and converts categorical mutations to binary.

### Challenge 4: Class Imbalance
**Problem**: 62% LGG vs 38% GBM in the dataset.  
**Solution**: Used `class_weight='balanced'` in classifiers and stratified cross-validation.

### Challenge 5: High Dimensionality
**Problem**: 47 features including one-hot encoded diagnosis categories.  
**Solution**: Feature importance analysis and regularization (Ridge/Lasso) to identify key predictors.

---

## Future Enhancements

1. **Deep Learning**: Implement neural networks for potential performance gains
2. **Survival Analysis**: Predict patient survival time using Cox proportional hazards models
3. **Multi-class Classification**: Predict specific glioma subtypes (Astrocytoma, Oligodendroglioma, etc.)
4. **External Validation**: Test model on independent cohorts from other institutions
5. **Web Application**: Deploy model as a web service for clinical use
6. **Feature Selection**: Use LASSO or recursive feature elimination to reduce dimensionality
7. **Hyperparameter Tuning**: Grid search or Bayesian optimization for optimal parameters

---

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Standards
- Follow PEP 8 style guide for Python code
- Add docstrings to all functions
- Include unit tests for new features
- Update documentation as needed

---

## License

This project is part of an academic assignment for the Practical Machine Learning course. The datasets are sourced from Kaggle and are subject to their usage policies.

For educational and research purposes only. 

---

## Acknowledgments

- **The Cancer Genome Atlas (TCGA)**: For providing comprehensive cancer genomics data
- **Dr. Souheil Hanoune**: Course instructor and mentor
- **scikit-learn & XGBoost teams**: For excellent machine learning libraries
- **TCGA Research Network**: For establishing molecular classification standards for gliomas

---

## Citation

If you use this project in your research, please cite:

```bibtex
@misc{glioma_fusion_2025,
  title={Glioma Grading Prediction using Multi-Source Data Fusion},
  author={Melek and Amisha and Aarzoo and Prathmesh},
  year={2025},
  institution={Practical Machine Learning Course},
  howpublished={\url{https://github.com/benzartimelek/glioma-grading-ml-fusion}}
}
```
---

**Last Updated**: December 27, 2025  
**Version**: 1.0  
**Status**: ✅ Complete
