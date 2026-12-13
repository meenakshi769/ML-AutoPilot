# ML-AutoPilot 🤖

### Machine Learning Automation Using Streamlit

ML-AutoPilot is an interactive web application built using Python and Streamlit that automates the machine learning workflow. It allows users to upload datasets, explore data, preprocess features, train machine learning models, optimize hyperparameters, and evaluate model performance through a simple and user-friendly interface.

The project currently uses the **Online Shoppers Purchasing Intention Dataset** to demonstrate how machine learning can predict customer purchasing behavior.

## 🚀 Features

- **Dataset Upload:** Upload CSV datasets.
- **Data Overview:** View dataset previews, statistics, missing values, and duplicates.
- **Data Cleaning:** Handle missing values, duplicates, and unwanted columns.
- **Exploratory Data Analysis:** Visualize distributions, relationships, and correlations.
- **Data Preprocessing:** Apply encoding and feature scaling.
- **Model Training:** Train multiple machine learning algorithms.
- **Hyperparameter Tuning:** Optimize models using GridSearchCV.
- **Model Evaluation:** View accuracy, precision, recall, F1-score, and confusion matrices.
- **Download Reports:** Download processed datasets, predictions, trained models, and results.

## 📊 Dataset

**Dataset Name:** Online Shoppers Purchasing Intention Dataset

**Dataset File:** `online_shoppers_intention.csv`

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

### Dataset Information

- **Total Records:** 12,330
- **Total Features:** 17 input features and 1 target variable.
- **Target Variable:** `Revenue`
- **Problem Type:** Binary Classification

### Objective of the Dataset

The dataset contains information about visitors' browsing behavior on an e-commerce website. It includes details such as page visits, time spent on pages, bounce rates, exit rates, visitor type, and other session-related information.

The goal is to predict whether a website visitor will make a purchase (`True`) or not (`False`).

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## 📂 Project Structure

```text
ML-AutoPilot/
│
├── app.py
├── requirements.txt
├── .gitignore
├── online_shoppers_intention.csv
└── README.md
```

## ⚙️ Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/meenakshi769/ML-AutoPilot.git
```

2. Navigate to the project folder:

```bash
cd ML-AutoPilot
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

5. Open the local URL displayed in your terminal to access the application.

## 🎯 Objective

The objective of ML-AutoPilot is to simplify and automate the machine learning process by providing an easy-to-use interface for data analysis, preprocessing, model training, hyperparameter optimization, and evaluation.

Using the Online Shoppers Purchasing Intention Dataset, the application demonstrates how machine learning techniques can help analyze customer behavior and predict purchasing intentions.

## 👩‍💻 Author

**Meenakshi**
