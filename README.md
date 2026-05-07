# Customer Churn Prediction using Neural Networks

##  Project Overview
This project focuses on predicting customer churn using a Feed-Forward Neural Network (FNN).  
The objective is to analyze customer behavior data, preprocess the dataset, train a neural network model, and evaluate its performance using different hyperparameter configurations.

---

##  Objective
To build a neural network model capable of predicting whether a customer is likely to churn.

Target Variable:
- `1` → Customer Churned
- `0` → Customer Retained

---

##  Dataset Information
Dataset Used: `customer_churn_nn.csv`

### Feature Types
#### Numerical Features
- tenure
- monthly_charges
- total_charges
- login_days
- support_tickets
- avg_delay
- data_usage
- satisfaction_score
- complaint_recency
- discounts
- referrals

#### Categorical Features
- region
- plan_type
- contract_type
- payment_method

### Target Feature
- `churn`

---

## Tasks Performed

### 1. Dataset Understanding
- Loaded and explored dataset
- Checked rows and columns
- Identified feature types
- Performed missing value analysis
- Generated statistical summaries
- Visualized churn distribution

### 2. Data Preprocessing
- Removed unnecessary identifier column (`customer_id`)
- Handled missing values
- Encoded categorical variables using One-Hot Encoding
- Standardized numerical features
- Split dataset into training and testing sets

### 3. Neural Network Model Building
- Built Feed-Forward Neural Network using TensorFlow/Keras
- Added:
  - Input layer
  - Hidden layers
  - Output layer
- Used:
  - ReLU activation
  - Sigmoid activation
  - Adam optimizer
  - Binary Crossentropy loss function

### 4. Training and Evaluation
- Trained the neural network model
- Evaluated:
  - Training accuracy
  - Validation accuracy
  - Testing accuracy
- Generated:
  - Accuracy graph
  - Loss graph
  - Confusion matrix
  - Classification report

### 5. Hyperparameter Experimentation
Tested multiple configurations by changing:
- Number of neurons
- Number of epochs
- Activation functions
- Hidden layer configurations

Compared model performances using accuracy metrics.

---
##  Technologies Used
- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

##  Model Performance
The best-performing neural network configuration achieved strong prediction accuracy on the customer churn dataset.

Evaluation metrics included:
- Accuracy
- Loss
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

##  Hyperparameter Experiments

| Experiment | Hidden Layers | Neurons | Activation | Epochs | Accuracy |
|------------|---------------|----------|------------|---------|----------|
| Exp 1 | 1 | 16 | ReLU | 20 | XX% |
| Exp 2 | 2 | 32,16 | ReLU | 20 | XX% |
| Exp 3 | 2 | 16,8 | Tanh | 50 | XX% |

---

## Project Structure

```bash
part-1-neural-network-analysis/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_comparison_table.csv
    ├── accuracy_graph.png
    ├── loss_graph.png
    ├── confusion_matrix.png
    └── evaluation_outputs.png


## Dataset link
https://drive.google.com/drive/folders/1Aihn49cUYMjCgeCTFBTyprjrgZO3UY6r