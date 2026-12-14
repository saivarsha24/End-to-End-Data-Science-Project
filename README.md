# 📊 Reddit Trending Post Prediction

## 📌 Project Overview

This project explores Reddit post engagement and uses Machine Learning to predict whether a Reddit post will become **Trending** based on its title and posting time.

The goal is to identify patterns in Reddit posts and understand which features contribute to higher engagement.

Using historical Reddit data, this project applies data preprocessing, feature engineering, and multiple classification algorithms to predict trending posts.

## 🎯 Objectives

- Explore Reddit posting activity and engagement patterns.
- Identify trends based on post scores and posting dates.
- Clean and preprocess text data.
- Engineer meaningful numerical and text-based features.
- Train and compare different Machine Learning models.
- Evaluate model performance on unseen future data.
- Identify the most predictive features and analyze incorrect predictions.

## 🛠️ Technologies Used

- **Python** – Main programming language
- **Pandas & NumPy** – Data manipulation and analysis
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning and model evaluation
- **TF-IDF** – Text feature extraction
- **Jupyter Notebook** – Development environment

## 📂 Project Workflow

### 1. Data Loading & Exploration
- Load and inspect the Reddit dataset.
- Identify relevant columns, including post titles, scores, and timestamps.
- Handle missing values.
- Explore posting activity and trending patterns.

### 2. Target Variable Creation
A post is classified as **Trending** if it falls within the top 10% of post scores among posts published on the same day.

- `1` – Trending
- `0` – Non-Trending

### 3. Data Preprocessing
- Convert text to lowercase.
- Remove URLs, punctuation, and unnecessary characters.
- Prepare chronological training and testing datasets.
- Use an 80/20 time-based split to evaluate predictions on future data.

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
- TF-IDF representation of Reddit post titles.
- Up to 300 keyword features.

### 5. Machine Learning Models

Three classification algorithms are implemented and compared:

- Logistic Regression
- Random Forest
- Gradient Boosting

The models are evaluated using 3-fold time-series cross-validation.

### 6. Model Evaluation

The models are compared using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

The best-performing model is selected based on ROC-AUC and evaluated on the unseen future test dataset.

### 7. Error Analysis

The project also examines incorrect predictions, including:
- False Positives
- False Negatives

The analysis helps understand where the model struggles to identify trending posts.

## 📈 Visualizations

The notebook generates two main visualizations:

**1. Trend Exploration (`trend_exploration.png`)**
- Trending vs. non-trending post distribution.
- Reddit posting activity by hour.
- Trending rate by posting hour.

**2. Model Evaluation (`model_evaluation.png`)**
- Confusion matrix.
- Top 10 most predictive features.

## 📁 Repository Structure

```text
Reddit-Trending-Post-Prediction/
│
├── Reddit Dataset.ipynb
├── trend_exploration.png
├── model_evaluation.png
└── README.md
```

*The visualization images are generated when the notebook is executed.*

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

3. Download or provide the Reddit dataset.

4. Update the `DATA_PATH` variable in the notebook to point to your dataset.

5. Open and run the notebook:

```bash
jupyter notebook
```

6. Execute the notebook cells in order to explore the data, train the models, and evaluate the results.

## 📊 Results

The project compares three Machine Learning models and selects the best-performing model using ROC-AUC.

Final performance metrics, model comparisons, and feature importance results are generated during notebook execution.

*Actual evaluation scores can be added here after running the notebook.*

## 💡 Key Learning Outcomes

- Practical experience with data preprocessing and exploratory data analysis.
- Understanding text vectorization using TF-IDF.
- Applying feature engineering to real-world text data.
- Training and comparing multiple classification models.
- Understanding time-based validation and data leakage prevention.
- Evaluating classification performance and interpreting model errors.

## 👩‍💻 Author

Created as a Machine Learning and Data Science project exploring Reddit engagement patterns and predictive modelling.
