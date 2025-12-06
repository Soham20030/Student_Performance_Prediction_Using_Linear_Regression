# Student Performance Predictor Using Linear Regression

A machine learning project that predicts student academic performance using linear regression. The model analyzes various factors including study hours, previous scores, extracurricular activities, sleep hours, and practice patterns to forecast student performance index.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Model Performance](#model-performance)
- [Project Structure](#project-structure)
- [Results](#results)

## 🎯 Overview

This project implements a linear regression model to predict student performance based on multiple academic and lifestyle factors. The model is trained on a dataset of 10,000 student records and achieves good predictive accuracy with proper data preprocessing and feature scaling.

## ✨ Features

- **Data Preprocessing**: Handles categorical encoding and feature scaling
- **Exploratory Data Analysis**: Visualizes relationships between features and target variable
- **Model Training**: Implements linear regression with train-test split
- **Model Evaluation**: Comprehensive evaluation using MSE and RMSE metrics
- **Visualizations**: Scatter plots for feature analysis and prediction accuracy
- **Prediction Capability**: Can predict performance for new student data

## 📊 Dataset

The dataset contains **10,000 student records** with the following features:

- **Hours Studied**: Number of hours spent studying (integer)
- **Previous Scores**: Previous academic scores (integer)
- **Extracurricular Activities**: Participation in extracurricular activities (Yes/No)
- **Sleep Hours**: Average hours of sleep per day (integer)
- **Sample Question Papers Practiced**: Number of practice papers completed (integer)
- **Performance Index**: Target variable - student performance index (float)

**Dataset Statistics:**
- Total records: 10,000
- Features: 5
- Missing values: None
- Data types: Mixed (integer, float, object)

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning library
  - `LinearRegression`: Model implementation
  - `train_test_split`: Data splitting
  - `StandardScaler`: Feature scaling
  - `mean_squared_error`: Model evaluation

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd NN
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib scikit-learn
```

Or install from requirements.txt (if available):
```bash
pip install -r requirements.txt
```

## 🚀 Usage

1. Ensure the `Student_Performance.csv` file is in the same directory as the notebook.

2. Open and run the Jupyter notebook:
```bash
jupyter notebook Student_Performance_Predictor_Using_Linear_Regression.ipynb
```

3. Execute all cells sequentially to:
   - Load and explore the dataset
   - Preprocess the data
   - Train the model
   - Evaluate performance
   - Make predictions

### Making Predictions

To predict performance for a new student, use the following feature order:
1. Hours Studied
2. Previous Scores
3. Extracurricular Activities (1 = Yes, 0 = No)
4. Sleep Hours
5. Sample Question Papers Practiced

Example:
```python
example_input = [[7, 80, 1, 4, 3]]  # Student with 7 study hours, 80 previous score, etc.
example_input_scaled = scaler.transform(example_input)
prediction = lr.predict(example_input_scaled)
print(f"Predicted Performance Index: {prediction[0]}")
```

## 📈 Model Performance

The model achieves the following performance metrics:

| Metric | Training Set | Test Set |
|--------|--------------|----------|
| **MSE** | 4.1697 | 4.0826 |
| **RMSE** | 2.0420 | 2.0206 |

### Model Coefficients

The linear regression model identified the following feature importance:

- **Previous Scores**: 17.6373 (highest impact)
- **Hours Studied**: 7.4013
- **Sleep Hours**: 0.8100
- **Sample Question Papers Practiced**: 0.5488
- **Extracurricular Activities**: 0.3043

**Intercept**: 55.31

## 📁 Project Structure

```
NN/
│
├── Student_Performance_Predictor_Using_Linear_Regression.ipynb
├── Student_Performance.csv
└── README.md
```

## 📊 Results

The project includes:

1. **Data Exploration**: Statistical summaries and data type analysis
2. **Feature Visualization**: Scatter plots showing relationships between each feature and performance index
3. **Model Training**: Linear regression model trained on 80% of the data (8,000 samples)
4. **Model Evaluation**: Tested on 20% of the data (2,000 samples)
5. **Prediction Visualization**: True vs Predicted scatter plots for both training and test sets

The model shows good generalization with similar performance on both training and test sets, indicating minimal overfitting.

## 🔮 Future Improvements

- Implement additional regression models (Ridge, Lasso, Polynomial Regression)
- Add feature engineering and selection techniques
- Include cross-validation for more robust evaluation
- Create a web interface for easy predictions
- Add more evaluation metrics (R² score, MAE)
- Implement model persistence (save/load trained model)

## 📝 License

This project is open source and available for educational purposes.

## 👤 Author

Created as a machine learning project for predicting student performance.

---

**Note**: This project is for educational purposes and demonstrates the application of linear regression in predicting student academic performance.

