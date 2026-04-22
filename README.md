# 🚗 VANET Malicious Node Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)
![Accuracy](https://img.shields.io/badge/Accuracy-94%25-success.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 📋 Overview

Machine learning system for detecting malicious nodes in Vehicular Ad-Hoc Networks (VANETs). Achieves **94% accuracy** in identifying cyber attacks including Sybil attacks, blackhole attacks, and denial-of-service patterns across a 5,000-node network dataset.

## 🎯 Project Goals

- Detect malicious behavior in vehicular networks using supervised learning
- Optimize model performance through feature engineering and hyperparameter tuning
- Provide comprehensive analysis of attack patterns in VANET environments

## 🛠️ Technologies Used

- **Python 3.9+**
- **scikit-learn** - Machine Learning (Random Forest, Logistic Regression)
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Development environment

## 📊 Dataset

- **Size:** 5,000 network nodes
- **Features:** 20 behavioral features including:
  - Position coordinates (GPS data)
  - Speed and direction metrics
  - Packet transmission statistics
  - Latency measurements
  - Trust scores
  - Attack indicators

## 🏆 Key Results

| Metric | Before Optimization | After GridSearchCV |
|--------|--------------------|--------------------|
| Accuracy | 87% | **94%** |
| F1-Score | 0.87 | **0.94** |
| False Positive Rate | High | **40% reduction** |

## 💡 Key Features

- ✅ High accuracy detection of multiple attack types
- ✅ Feature engineering for improved model performance
- ✅ Comprehensive visualization of attack patterns
- ✅ Detailed model evaluation with multiple metrics
- ✅ Reproducible results with documented methodology

## 🔬 Methodology

### 1. Data Preprocessing
- Handled missing values using SimpleImputer
- Applied StandardScaler for feature normalization
- Performed train-test split (80-20 ratio)

### 2. Exploratory Data Analysis
- Correlation matrix analysis
- Feature importance ranking
- Attack pattern visualization
- Statistical summary of key metrics

### 3. Model Development
- **Baseline Model:** Logistic Regression
- **Primary Model:** Random Forest Classifier
- **Optimization:** GridSearchCV for hyperparameter tuning

### 4. Evaluation Metrics
- Accuracy: **94%**
- Precision, Recall, F1-Score
- ROC-AUC curves
- Confusion Matrix analysis

## 📁 Project Structure
vanet-ml-detection/
│
├── data/
│   └── vanet_malicious_nodes.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_model_training.ipynb
│   └── 03_model_evaluation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   └── visualization.py
│
├── results/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── feature_importance.png
│
├── requirements.txt
└── README.md

## 🚀 Installation & Usage

```bash
# Clone the repository
git clone https://github.com/Bharaneswarreddy/vanet-ml-detection.git
cd vanet-ml-detection

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
```

## 📈 Future Improvements

- [ ] Implement deep learning approaches (LSTM, CNN)
- [ ] Real-time detection system
- [ ] Expand dataset with more attack scenarios
- [ ] Deploy as web API for practical use

## 🎓 Academic Context

**Course:** Vehicular Networks (CNT 6528)  
**Institution:** Florida Atlantic University  
**Semester:** Fall 2024  
**Grade:** A-

## 📝 License

This project is licensed under the MIT License.

## 👤 Author

**Bharaneswar Reddy Gundra**
- LinkedIn: [bharaneswarreddygundra](https://linkedin.com/in/bharaneswarreddygundra)
- Email: bharaneswarreddygundra@gmail.com

---

⭐ If you found this project helpful, please consider giving it a star!
