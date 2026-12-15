# 🚀 Customer Churn Prediction – Churn Galaxy

## 📌 Project Overview

**Churn Galaxy** is a Machine Learning-based Customer Churn Prediction application developed using Python and Streamlit.

The project analyzes customer data, identifies patterns in customer behavior, segments customers into different groups, and predicts whether a customer is likely to leave a service.

The application provides an interactive dashboard where users can explore customer data, visualize churn patterns, evaluate machine learning models, and predict churn for individual customers or multiple customers using CSV uploads.

## 🎯 Project Objectives

- Analyze customer behavior and identify churn patterns.
- Understand the factors influencing customer churn.
- Perform Exploratory Data Analysis (EDA).
- Segment customers using K-Means Clustering.
- Build and evaluate Machine Learning classification models.
- Predict customer churn probability.
- Provide an interactive dashboard for data exploration and prediction.

## ✨ Key Features

### 1. Dashboard Overview
- Total number of customers.
- Customer churn rate.
- Average customer tenure.
- Average monthly charges.
- Interactive data visualizations.

### 2. Exploratory Data Analysis (EDA)
- Customer churn distribution.
- Churn analysis by contract type.
- Monthly charges comparison.
- Customer tenure distribution.
- Interactive customer data exploration.

### 3. Customer Segmentation
- K-Means Clustering algorithm.
- Customer grouping based on tenure, monthly charges, and total charges.
- Customer segment visualization.
- Cluster analysis.

### 4. Machine Learning Model Performance
The project compares different classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest

Model comparisons include evaluation with and without customer cluster information.

### 5. Customer Churn Prediction

**Single Customer Prediction**
- Enter individual customer information.
- Calculate churn probability.
- Display customer risk category.
- Identify the assigned customer segment.

**Batch Customer Prediction**
- Upload customer data through a CSV file.
- Generate predictions for multiple customers.
- View churn probabilities and risk categories.
- Download prediction results.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Interactive web application |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning |
| Plotly | Interactive visualizations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |

## 🤖 Machine Learning Algorithms

The project uses the following algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Means Clustering for customer segmentation

The prediction interface uses a lightweight Logistic Regression model.

### Model Evaluation Results

According to the included model metadata, the lightweight Logistic Regression model achieved:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 73.24% |
| Precision | 49.74% |
| Recall | 78.07% |
| F1 Score | 0.608 |
| ROC-AUC | 0.835 |

## 📂 Project Structure

```text
customer-churn-prediction/
│
├── .streamlit/
│   └── config.toml
│
├── EDA/
│   ├── churn_by_contract.png
│   ├── churn_distribution.png
│   ├── monthly_charges_by_churn.png
│   └── tenure_distribution.png
│
├── data/
│   ├── clean_with_clusters.csv
│   ├── model_comparison.csv
│   ├── figures/
│   └── interim/
│
├── models/
│   ├── best_churn_model.pkl
│   ├── churn_model_lite.pkl
│   ├── churn_model_lite_info.json
│   ├── churn_scaler.pkl
│   ├── clustering_scaler.pkl
│   └── model_info.pkl
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_segmentation.ipynb.ipynb
│   └── new_03_churn_prediction.ipynb
│
├── app.py
├── cleaned_dataset.csv
├── feature_columns.json
├── inspect_clusters.py
├── inspect_model.py
├── requirements.txt
└── train_lite_model.py
```

## ⚙️ Installation and Setup

Follow these steps to run the project on your local computer.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/customer-churn-prediction.git
```

### Step 2: Navigate to the Project Folder

```bash
cd customer-churn-prediction
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Mac/Linux:**

```bash
source .venv/bin/activate
```

### Step 5: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

```bash
streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 📊 Prediction Input Features

The lightweight prediction model uses the following seven input features:

- Contract
- Tenure
- Monthly Charges
- Internet Service
- Payment Method
- Tech Support
- Online Security

## 📈 Model Retraining

To retrain the lightweight Logistic Regression model, run:

```bash
python train_lite_model.py
```

The trained model and its metadata are saved in the `models/` directory.

## 🔮 Future Improvements

- Improve model prediction performance.
- Add more advanced Machine Learning algorithms.
- Implement additional customer behavior analytics.
- Improve customer retention recommendations.
- Deploy the application online.
- Add more interactive dashboard features.

## 👨‍💻 Project Information

**Project Name:** Customer Churn Prediction – Churn Galaxy

**Project Type:** Machine Learning / Data Science

**Application Framework:** Streamlit

**Programming Language:** Python

---

⭐ If you find this project interesting, consider giving the repository a star!

**Thank you for visiting Churn Galaxy!**
