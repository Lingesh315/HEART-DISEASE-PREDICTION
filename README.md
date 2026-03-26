Heart Disease Prediction using Machine Learning

Project Overview:
    This project aims to predict whether a person has heart disease using machine learning techniques. By analyzing patient health data such as age, cholesterol, heart rate, and ECG results, the model helps in early detection and supports better medical decisions.


Objectives:

  * Perform complete data analysis (EDA)
  * Build multiple machine learning models
  * Compare model performance
  * Select the best model for prediction
  * Provide insights and suggestions for healthcare improvement


Dataset Information:

  * The dataset contains 14 columns includes patient information like:
        * Age, Sex
        * Blood Pressure
        * Cholesterol
        * Heart Rate
        * ECG results
        * Chest Pain Type
        * Number of Major Vessels

Target Variable:
   heart_disease_present → 0 (No), 1 (Yes)


Tools & Technologies Used:

  * Programming Language: Python
  * Libraries: Pandas, NumPy
  * Visualization: Matplotlib, Seaborn
  * Machine Learning: Scikit-learn
  * Environment: Jupyter Notebook

Project Workflow (Step-by-Step)

Data Collection:

Dataset was loaded into Jupyter Notebook using Pandas.


Data Understanding:
  Checked:
    * Data types (info())
    * Summary statistics (describe())
    * Missing values
    * Duplicates


Exploratory Data Analysis (EDA):

  * Visualized distributions using histograms and count plots
  * Analyzed relationships using:
  * Box plots
  * Correlation heatmap
  * Identified important features affecting heart disease


Feature Engineering:

   Separated features into:
    * Numeric features
    * Categorical features
    * Binary features
    * Handled categorical variables using One-Hot Encoding
    * Scaled numerical data using StandardScaler


Data Splitting:

  Split data into:
     * Training set (80%)
     * Testing set (20%)

Used stratified sampling to maintain class balance


Model Building:

Built multiple machine learning models:

   * Logistic Regression
   * Random Forest
   * K-Nearest Neighbors (KNN)
   * Gradient Boosting
   * Support Vector Machine (SVM)


Model Evaluation:

Evaluated models using:
    * Accuracy
    * Precision
    * Recall
    * F1-Score
    * ROC-AUC

Focused on Recall because missing a heart disease case is dangerous.



Model Comparison:

  * Compared all models using performance metrics
  * Selected the best model based on:
        Highest ROC-AUC
        Highest Recall


Final Model Selection:

  * SVM (Support Vector Machine) performed best
    Achieved:
     * High accuracy
     * Excellent ROC-AUC (~0.97)
     * 100% Recall (no missed cases)


Model Interpretation:

  * Used Permutation Importance to identify important features
  * Key factors influencing heart disease:
        * Number of major vessels
        * ST depression (oldpeak)
        * Maximum heart rate


Key Insights:

  * Lower maximum heart rate is linked to higher risk
  * More blocked vessels strongly indicate heart disease
  * ECG-related features are highly important predictors


Business / Healthcare Impact:

  * Helps in early detection of heart disease
  * Supports doctors in decision-making
  * Reduces risk of life-threatening conditions
  * Can be integrated into hospital systems for real-time prediction


Challenges Faced:

  * Handling categorical variables correctly
  * Dealing with unseen categories in test data
  * Choosing the right evaluation metric (Recall over Accuracy)
  * Interpreting non-linear models like SVM


Future Improvements:

  * Use larger real-world datasets
  * Perform hyperparameter tuning
  * Deploy as a web application
  * Integrate with hospital databases


Conclusion:
    This project successfully demonstrates how machine learning can be used to predict heart disease with high accuracy. The selected SVM model ensures maximum safety by detecting all high-risk patients, making it suitable for real-world healthcare applications.


How to Run the Project:

Step 1: Clone the repository

Step 2: Navigate to the project folder
    
Step 3: Install required libraries
 
Step 4: Run Jupyter Notebook


