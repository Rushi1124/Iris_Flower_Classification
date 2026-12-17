# Iris Flower Classification

## Project Objective 
Build a Machine Learning model to predict species of an Iris flower based on its measurements.

## Dataset 
Built-in iris flower dataset from scikit-learn.

## Algorithm Used
- K-Nearest Neighbors (KNN)
- Number of Neighbors (K): 5

## Features Used 
- Sepal Length
- Sepal Width 
- Petal Length 
- Petal Width 

## Target 
- Species 

## Data Preprocessing 
- Loaded scikit-learn dataset into pandas DataFrame.
- Separated Features (X) and Target (y).
- Split the dataset into training and testing sets.
- Applied StandardScaler for feature scaling.
- Used Pipeline to combine feature scaling and KNN model during cross-validation.

## Evaluation Metrics
- Accuracy 
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Cross-Validation Score 

## Libraries Used 
- Pandas 
- NumPy
- Matplotlib
- Seaborn 
- scikit-learn 

## Results 
### Original KNN Model 
- Accuracy: 100% 
- Precision: 100%
- Recall: 100%
- F1-Score: 100%
- Average Cross-Validation Score: 97.33%

### Scaled KNN Model (With StandardScaler)
- Accuracy: 100% 
- Precision: 100%
- Recall: 100% 
- F1-Score: 100% 
- Average Cross-Validation Score(Pipeline): 96%

## Conclusion 
Both models achieved 100% accuracy on the test datase. Cross-Validation scores were 97.33% for original KNN model and 96% for the scaled KNN model. 

Feature Scaling did not improve the cross-validation score in this project.