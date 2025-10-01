# Instagram Fake Account Detection

## 📊 Project Overview

This project focuses on detecting fake Instagram accounts using machine learning techniques. The goal is to analyze various account features and build a predictive model that can distinguish between genuine and fake/spam accounts with high accuracy.

## 🎯 Problem Statement

With the increasing prevalence of fake accounts on social media platforms, there's a growing need for automated systems that can identify and flag potentially fraudulent accounts. This project addresses this challenge by developing a machine learning model that analyzes various account characteristics to detect fake Instagram accounts.

## 📁 Dataset

The dataset contains 576 Instagram accounts with the following features:

### Features:
- `profile pic`: Whether the account has a profile picture (1) or not (0)
- `nums/length username`: Ratio of numbers to length of username
- `fullname words`: Number of words in the full name
- `nums/length fullname`: Ratio of numbers to length of full name
- `name==username`: Whether the username matches the display name (1) or not (0)
- `description length`: Length of the account's bio/description
- `external URL`: Whether the account has an external URL in bio (1) or not (0)
- `private`: Whether the account is private (1) or public (0)
- `#posts`: Number of posts
- `#followers`: Number of followers
- `#follows`: Number of accounts followed
- `fake`: Target variable - fake account (1) or genuine (0)

## 🛠️ Technologies Used

- **Python 3.7+**
- **Libraries:**
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical data visualization
  - `scikit-learn` - Machine learning algorithms and model evaluation

## 📋 Prerequisites

Make sure you have Python installed on your system. You can download it from [python.org](https://www.python.org/).

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd InstagramFakeAccount-Prediction-main
   ```

2. **Install required packages:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

4. **Open and run the notebook:**
   - Navigate to `instagram-fake-account-prediction.ipynb`
   - Run the cells sequentially to execute the analysis

## 📊 Data Analysis

The notebook includes the following analysis steps:

1. **Data Loading and Initial Exploration**
   - Loading the dataset
   - Basic data inspection
   - Checking for missing values

2. **Exploratory Data Analysis (EDA)**
   - Statistical summary of features
   - Distribution analysis
   - Correlation between features
   - Feature importance analysis

3. **Data Preprocessing**
   - Handling missing values
   - Feature scaling
   - Train-test split

4. **Model Building**
   - Training machine learning models
   - Model evaluation
   - Performance comparison

## 🤖 Machine Learning Models

The project implements and compares the performance of various machine learning algorithms for fake account detection, including:

### Traditional Machine Learning Models
- **Logistic Regression** - Baseline model for binary classification
- **Random Forest Classifier** - Ensemble method using multiple decision trees
- **Support Vector Machine (SVM)** - Effective in high-dimensional spaces
- **Decision Tree Classifier** - Simple and interpretable model
- **K-Nearest Neighbors (KNN)** - Instance-based learning algorithm
- **Gradient Boosting (XGBoost/LightGBM)** - Powerful ensemble technique that builds trees sequentially
- **Naive Bayes** - Probabilistic classifier based on Bayes' theorem
- **Multi-layer Perceptron (MLP)** - Basic neural network architecture

### Advanced Techniques
- **Ensemble Methods**
  - Stacking (Meta-ensemble of different models)
  - Voting Classifier (Hard & Soft Voting)
  - Bagging Classifier

- **Deep Learning Models** (for more complex feature extraction)
  - Feedforward Neural Networks
  - Long Short-Term Memory (LSTM) for sequential data
  - Graph Neural Networks (GNN) for social network analysis

### Model Optimization
- Hyperparameter tuning using GridSearchCV/RandomizedSearchCV
- Feature importance analysis
- Cross-validation strategies
- Class imbalance handling (SMOTE, class weights)

## 📈 Results

*(Add your model's performance metrics and results here after training)*

## 🎯 Key Findings

*(Add your key findings and insights from the analysis)*

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📝 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Dataset sourced from [Kaggle](https://www.kaggle.com/)
- Special thanks to the open-source community for their valuable contributions

## 📧 Contact

For questions or feedback, please open an issue or reach out via email.

---

