# Diabetes Progression Prediction Using Artificial Neural Network (ANN)

## 1. Project Overview

This project focuses on predicting diabetes disease progression using an Artificial Neural Network (ANN).

The project uses the **Diabetes dataset from Scikit-learn** and applies deep learning techniques to predict a quantitative measure of disease progression one year after the baseline examination.

This is a supervised machine learning regression problem.

## 2. Dataset Information

- **Dataset:** Scikit-learn Diabetes Dataset
- **Total Records:** 442
- **Input Features:** 10
- **Target Variable:** Diabetes disease progression

### Input Features

1. Age
2. Sex
3. BMI – Body Mass Index
4. BP – Average Blood Pressure
5. S1 – Total Serum Cholesterol
6. S2 – Low-Density Lipoproteins
7. S3 – High-Density Lipoproteins
8. S4 – Total Cholesterol / HDL Ratio
9. S5 – Log of Serum Triglycerides
10. S6 – Blood Sugar Level

## 3. Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## 4. Project Workflow

The project was completed through the following steps:

1. Dataset loading
2. Data inspection and understanding
3. Checking missing values and duplicate records
4. Exploratory Data Analysis (EDA)
5. Feature distribution visualization
6. Target variable distribution analysis
7. Correlation heatmap
8. Feature-target relationship visualization
9. Data preprocessing and feature scaling
10. Train-test splitting
11. Building the initial ANN model
12. Model training and evaluation
13. Improving the ANN architecture
14. Comparing initial and improved model performance

## 5. Artificial Neural Network Architecture

### Initial ANN Model

- Input Layer: 10 features
- Hidden Layer: 16 neurons
- Activation Function: ReLU
- Output Layer: 1 neuron
- Output Activation: Linear
- Optimizer: Adam
- Loss Function: Mean Squared Error

### Improved ANN Model

- Input Layer: 10 features
- Hidden Layer 1: 64 neurons with ReLU activation
- Dropout: 0.2
- Hidden Layer 2: 32 neurons with ReLU activation
- Dropout: 0.2
- Output Layer: 1 neuron with Linear activation
- Optimizer: Adam
- Early Stopping: Used to monitor validation loss and restore the best weights.

## 6. Model Evaluation

The models were evaluated using:

- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.
- **R² Score:** Measures how well the model explains the variation in the target variable.

### Performance Comparison

| Model | MSE | R² Score |
|---|---:|---:|
| Initial ANN | 6557.90 | -0.2378 |
| Improved ANN | 2862.40 | 0.4597 |

### Result Analysis

- The improved ANN achieved a lower Mean Squared Error.
- MSE decreased by approximately **56.35%**.
- The R² score improved from **-0.2378 to 0.4597**.
- The improved model performed better than the initial model on the selected test dataset.

The results indicate that modifying the ANN architecture and applying dropout and early stopping improved model performance on this test split.

## 7. Conclusion

This project demonstrates the application of Artificial Neural Networks for predicting diabetes disease progression using a regression approach.

The initial ANN model was developed and evaluated. Its architecture was then improved using additional hidden layers, dropout, and early stopping.

The improved model achieved better performance, with a lower MSE and a higher R² score compared to the initial model.

This project helped develop practical knowledge of:

- Deep Learning
- Artificial Neural Networks
- Data preprocessing
- Exploratory Data Analysis
- Model training and evaluation
- Model improvement techniques

## 8. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-link>
```

### Step 2: Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Run the Notebook

Open the notebook:

`Diabetes_Progression_Prediction_Using_Artificial_Neural_Network_.ipynb`

Run all cells sequentially to reproduce the analysis and results.

## 9. Repository Structure

```text
Diabetes-Progression-Prediction-ANN/
│
├── Diabetes_Progression_Prediction_Using_Artificial_Neural_Network_.ipynb
│
└── README.md
```

## 10. Disclaimer

This project is developed for academic and educational purposes only. The model is not intended for medical diagnosis, clinical decisions, or treatment recommendations.

---

**Project Domain:** Deep Learning  
**Problem Type:** Supervised Learning – Regression  
**Model:** Artificial Neural Network (ANN)
