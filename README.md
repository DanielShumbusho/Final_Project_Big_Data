# 🩺 Breast Cancer Prediction Project

## 📜 Project Overview

This project focuses on building a **machine learning model** to predict the diagnosis of breast cancer (**benign** or **malignant**) using a **supervised classification approach**.  
It uses the **Wisconsin Diagnostic Breast Cancer (WDBC)** dataset — a popular benchmark in the machine learning community.

The project follows a complete **data science workflow**, including:

- Data cleaning
- Exploratory Data Analysis (EDA)
- Model training and evaluation
- Deployment preparation

A **Logistic Regression** model is trained and saved for future predictions. The cleaned dataset is also prepared for **visualization in Power BI**.

---

## 🎯 Project Goal

Develop a **robust classification model** that accurately predicts whether a breast mass is benign or malignant, based on features computed from a digitized image of a fine needle aspirate (**FNA**).  
The model is evaluated for its ability to **correctly classify** both cases.

---

## 📂 Dataset

**Source:** [UCI Machine Learning Repository](<https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)>)

- **Instances:** 569
- **Attributes:** 32 (ID, Diagnosis, and 30 real-valued features)
- **Target Variable:** `diagnosis` (`M` = Malignant, `B` = Benign)
- **Key Features:** radius, texture, perimeter, area, smoothness, etc. (each with mean, standard error, and “worst” values)
- **Missing Values:** None

---

## 🛠️ Methodology & Workflow

**1️⃣ Data Loading & Exploration**

- The `wdbc.data` file was loaded into a **Pandas DataFrame**.
- Column names were added using the `.names` file.

**2️⃣ Data Preprocessing**

- `diagnosis` was mapped from `M/B` to `Malignant/Benign` for clarity.
- `id` column was dropped as it does not aid prediction.

**3️⃣ Model Training**

- A **Logistic Regression** model from **scikit-learn** was used for its simplicity and interpretability.
- Data split: **80% training / 20% testing**
- Features were scaled with `StandardScaler` for optimal performance.

**4️⃣ Model Evaluation**

- Evaluated with standard classification metrics:
  - Accuracy
  - Confusion Matrix
  - Classification Report (Precision, Recall, F1-Score)

**5️⃣ Model Persistence**

- The trained model and scaler were saved using `joblib`.
- This enables future use without retraining.

**6️⃣ Data Visualization**

- The cleaned DataFrame was exported as a CSV.
- An interactive dashboard was created in **Power BI** for visual insights.

---

## 💻 Technologies Used

- **Python:** Core programming language
- **Pandas:** Data loading, cleaning, and manipulation
- **scikit-learn:** Machine learning (data split, scaling, model training, evaluation)
- **joblib:** Model and scaler persistence
- **Power BI:** Interactive dashboards and visualizations

---

## 📊 Power BI Dashboard Highlights

- Distribution of benign vs. malignant cases
- Average feature values per diagnosis
- Correlation heatmap of all features

---

## 🚀 Getting Started

To run this project locally:

```bash
# Clone the repository
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name

# Install dependencies
pip install pandas scikit-learn joblib

# Run the main script
python your_main_script_name.py
```

# ✍️ Author

## SHUMBUSHO UMUTONI Daniel — 24843
