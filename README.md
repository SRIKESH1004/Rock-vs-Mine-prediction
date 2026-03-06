# Rock vs Mine Prediction System

## Overview
This project implements a machine learning classification model that uses sonar signals to distinguish between rocks and mines. The model is built using **Logistic Regression** and trained on sonar frequency characteristics to accurately classify unknown objects.

## Dataset
- **File**: `sonar_data.csv`
- **Description**: Sonar signals bounced off different objects
- **Total Samples**: 208 instances
- **Classes**: 
  - **R** (Rock)
  - **M** (Mine)
- **Features**: 60 frequency characteristics of the sonar signal

## Project Structure
```
RockvsMine_prediction/
├── RockvsMine_prediction.ipynb    # Main Jupyter notebook
├── sonar_data.csv                  # Dataset file
└── README.md                       # This file
```

## Dependencies
```
numpy
pandas
scikit-learn
```

## How It Works

### 1. **Data Collection and Processing**
   - Load the sonar dataset from CSV file
   - Analyze data distribution and statistical measures
   - Check class balance (Rock vs Mine counts)

### 2. **Data Preparation**
   - Separate features (X) and labels (Y)
   - Split data into training (90%) and testing (10%) sets
   - Use stratification to maintain class distribution

### 3. **Model Training**
   - Algorithm: Logistic Regression
   - Fit the model on training data
   - The model learns the decision boundary between rocks and mines

### 4. **Model Evaluation**
   - Calculate accuracy on training data
   - Calculate accuracy on test data
   - Compare results to assess overfitting/underfitting

### 5. **Prediction**
   - Use the trained model to make predictions on new sonar signals
   - Provide classification result (Rock or Mine)

## Usage

### Running the Notebook
1. Open `RockvsMine_prediction.ipynb` in Jupyter Notebook
2. Execute cells sequentially to:
   - Load and explore the data
   - Train the logistic regression model
   - Evaluate model performance
   - Make predictions on sample sonar signals

### Making Predictions
The notebook includes a predictive system that takes a tuple of 60 sonar frequency values and outputs:
- Prediction: Rock (R) or Mine (M)

Example:
```python
input_data = (0.0249, 0.0119, 0.0277, ...) # 60 features
prediction = model.predict(input_data_reshaped)
```

## Results
The model is evaluated using accuracy metrics on both training and test datasets. The stratified split ensures balanced class representation in both sets.

## Technologies Used
- **Python 3.x**
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning library

## Key Components
- **LogisticRegression**: Binary classification model
- **train_test_split**: Data splitting utility
- **accuracy_score**: Model performance metric

## Notes
- The sonar dataset is a classic binary classification problem
- The 60 features represent normalized frequency characteristics
- Logistic Regression provides a simple yet effective baseline for this classification task
- The model's performance can be improved using advanced techniques like:
  - Feature scaling/normalization
  - Hyperparameter tuning
  - Ensemble methods
  - Cross-validation

## Author
Created for machine learning classification tasks on sonar signal analysis.

## License
Open for educational and research purposes.
