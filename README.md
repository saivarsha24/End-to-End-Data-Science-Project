# 📊 Reddit Trending Post Prediction

## 📌 Project Overview

This project is on Reddit post engagement which uses the help of Machine Learning to predict whether a Reddit post will be **Trending** based on its title and posting time.

The goal of this project is to identify patterns of Reddit posts by which of its features contribute to higher engagement.
This project applies data preprocessing, feature engineering, and multiple classification algorithms for the predict trending posts using historical Reddit data.

## 🎯 Objectives

- Explore Reddit posting activity and engagement patterns.
- Identification of trends based on post scores and posting dates.
- Clean and preprocess the text data.
- Developing meaningful numerical and text-based features.
- Train and compare different Machine Learning models.
- Test the model performance using unused data.
- Evaluate the predictive features and examine incorrect predictions.

## 🛠️ Technologies Used

- **Python** – Main programming language
- **Pandas & NumPy** – Data manipulation and analysis
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning and model evaluation
- **TF-IDF** – Text feature extraction
- **Databricks Notebook** – Development environment

## 📂 Project Workflow

### 1. Data Loading & Exploration
- Load and inspect the Reddit dataset.
- Identify relevant columns which includes post titles, scores, and timestamps.
- Handle all the null values.
- Explore posting activity and trending patterns.

### 2. Target Variable Creation
The classification of a **Trending** is when it falls within the top 10% of post scores amongst the posts published on the same day.

- `1` – Trending
- `0` – Non-Trending

### 3. Data Preprocessing
- Conversion of text to lowercase.
- Remove all the unnecessary URLs, punctuation, and characters for better processing.
- Prepare the training and testing datasets.
- Usage of 80/20 time-based split to evaluate the predictions on data that isn't used for testing.

### 4. Feature Engineering

The project uses the following features:

**Numerical Features**
- Text length
- Word count
- Exclamation mark count
- Punctuation count
- Posting hour
- Weekend indicator

**Text Features**
- Reddit post titles are represented by TF-IDF.
- Up to 300 keyword features.

### 5. Machine Learning Models

The three classification algorithms that are implemented and compared in this project:

- Logistic Regression
- Random Forest
- Gradient Boosting

The models are examined using 3-fold time-series cross-validation.

### 6. Model Evaluation

The models are compared using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

The selection of best-performing model is based on ROC-AUC and evaluated on the unseen future test dataset.

### 7. Error Analysis

The project evaluates incorrect predictions, including:
- False Positives
- False Negatives

This analysis helps us understand where the model is struggling to identify trending posts.

## 📈 Visualizations

The notebook generates two main visualizations:

**1. Trend Exploration (`trend_exploration.png`)**
- Trending vs. non-trending post distribution.
- Reddit posting activity by hour.
- Trending rate by posting hour.

**2. Model Evaluation (`model_evaluation.png`)**
- Confusion matrix.
- Top 10 most predictive features.

## 📊 Results

This project compares three Machine Learning models and then proceeds to select the best-performing model using ROC-AUC.

Final performance metrics, model comparisons, and feature importance results are generated during notebook execution.

## 💡 Key Learning Outcomes

- Gained practical experience with data preprocessing and data analysis.
- Understanding text vectorization using TF-IDF.
- Application of feature engineering to real-world text data.
- Training and comparison of multiple classification models.
- Understanding time-based validation and data leakage prevention.
- Assessing classification performance and interpreting model errors.

