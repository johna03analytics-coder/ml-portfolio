# ml-portfolio

Within this repository are three machine learning projects completed as part of a university module. These projects cover regression, classification, and neural networks using the scikit-learn library.

# Repository Structure 
1 - asteroid_regression.ipynb - Predicting asteroid diameter (Regression)
2 - stroke_classification.ipynb - Predicting stroke risk (Decision Tree)
3 - fitness_mlp.ipynb - Predicting fitness for training (Multilayer Perceptron)
4 - asteroid_data.parquet - compressed dataset (37mb) used for task 1 
5 - stroke.csv - used for task 2 
6 - fitness.csv - used for task 3

# Asteroid Diameter Prediction (Regression)
The objective was to predict the diameter of asteroids using orbital and physical characteristics from NASA's JPL Small-Body Database.
- The raw dataset was over 450MB. I forced string data types on ID columns to prevent memory buffer overflows during import, then converted the data to a highly compressed .parquet format to reduce the file size by over 90%.
- Conducted feature selection, handled missing values, applied feature scaling, and split the data into train/test sets.
- Trained a Linear Regression model and evaluated performance using Mean Squared Error (MSE) and R-squared.

# Stroke Risk Prediction (Decision Tree)
This task involved building a Decision Tree Classifier to predict stroke risk based on patient demographics and health metrics.
- Handled missing values (e.g., BMI) and encoded categorical variables (e.g., smoking status, work type).
- Applied feature standardisation and trained the Decision Tree model.
- Visualized the tree structure using Graphviz to interpret the decision rules.
- Evaluated using classification metrics (Accuracy, Precision, Recall).

# Fitness Classification (MLP)
This task involved building a Multilayer Perceptron (Neural Network) to classify whether individuals are fit for a high-intensity training program.
- Encoded categorical features and plotted the target class distribution.
- Standardised features and split the data into train/test sets.
- Trained an MLPClassifier and evaluated it using a confusion matrix and classification report.

# Used:
- Python for Pandas, NumPy
- Scikit-learn for Linear Regression, Decision Trees, MLP
- Matplotlib / Seaborn for Visualisations
*   **Graphviz** (Tree visualisation)
