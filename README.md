#  Breast Cancer Prediction using Machine Learning

## Project Overview
This project focuses on building a Machine Learning model to predict whether a breast tumor is **malignant (cancerous)** or **benign (non-cancerous)** based on diagnostic features.

The goal is to apply supervised learning techniques on real-world medical data and compare multiple models to identify the best-performing algorithm.



## Objective
- To classify breast cancer cases as malignant or benign
- To compare different machine learning models
- To identify important biological features influencing predictions
- To build a strong healthcare-based ML project for portfolio/resume



## Dataset Information
- Source: `sklearn.datasets.load_breast_cancer()`
- Total Samples: 569
- Features: 30 numerical features
- Target Classes:
  - `0` → Malignant
  - `1` → Benign

### Feature Types Include:
- Mean radius
- Mean texture
- Mean perimeter
- Mean area
- Smoothness, compactness, concavity, etc.



## Technologies Used
- Python 
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn



## Workflow

### 1. Data Loading
The dataset is loaded directly from sklearn and converted into a Pandas DataFrame for analysis.

### 2. Exploratory Data Analysis (EDA)
- Checked dataset structure
- Verified missing values
- Analyzed class distribution
- Visualized target variable distribution

### 3. Data Preprocessing
- Separated features (X) and target (y)
- Split data into training and testing sets (80/20)

### 4. Model Building
Two machine learning models were trained:
- Logistic Regression
- Random Forest Classifier

### 5. Model Evaluation
Models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

### 6. Feature Importance Analysis
Random Forest was used to identify the most influential features in prediction.



## Models Used

###  Logistic Regression
- Simple linear classification model
- Used as baseline model

###  Random Forest Classifier
- Ensemble learning method
- Provides better accuracy and feature importance insights

---

##  Results

| Model                 | Accuracy |
|----------------------|----------|
| Logistic Regression  | ~94–96%  |
| Random Forest        | ~95–98%  |

 Random Forest performed better in most cases.



##  Visualizations

###  Target Distribution
Shows the number of malignant vs benign cases.

###  Feature Importance
Highlights top contributing features like:
- Mean radius
- Mean texture
- Mean area

(Plots are available in the `/images` folder)



##  Key Insights
- Dataset is clean with no missing values
- Some features strongly influence prediction
- Random Forest provides better generalization than Logistic Regression
- Medical datasets can be effectively analyzed using ML techniques



