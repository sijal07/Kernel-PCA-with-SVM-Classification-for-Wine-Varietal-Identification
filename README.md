# Kernel-PCA-with-SVM-Classification-for-Wine-Varietal-Identification




Kernel PCA with SVM Classification on Wine Dataset
This project demonstrates the application of Kernel Principal Component Analysis (Kernel PCA) for dimensionality reduction followed by Support Vector Machine (SVM) classification on the Wine dataset.

Overview
The notebook performs the following steps:

Loads and preprocesses the Wine dataset

Splits the data into training and testing sets

Applies StandardScaler for feature standardization

Uses Kernel PCA for dimensionality reduction (RBF kernel, 2 components)

Trains an SVM classifier with RBF kernel

Evaluates model performance using confusion matrix and accuracy score

Visualizes the decision boundaries

Key Results
Accuracy: 35.56% (This suggests the model may need further tuning)

Visualization: 2D plot showing the decision boundaries after Kernel PCA transformation

Requirements
Python 3.x

NumPy

Pandas

Matplotlib

Scikit-learn

Files
kernalPCA.ipynb: Main Jupyter notebook containing the complete implementation

wine.csv: Dataset file (not included in this repository)

Usage
Ensure all required dependencies are installed

Place the wine.csv dataset in the same directory

Run the Jupyter notebook cells sequentially

Model Details
Dimensionality Reduction: Kernel PCA with RBF kernel, 2 components

Classifier: Support Vector Machine (SVM) with RBF kernel

Preprocessing: StandardScaler for feature normalization

Potential Improvements
Hyperparameter tuning for both Kernel PCA and SVM

Experiment with different kernel functions

Try alternative classification algorithms

Address the relatively low accuracy score
