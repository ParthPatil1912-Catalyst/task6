Task 6 K-Nearest Neighbors (KNN) Classification

Objective  
Implement and understand the K-Nearest Neighbors (KNN) algorithm for classification tasks using a real-world dataset (Iris Dataset).

Tools Used  
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

Steps Performed  

1. Data Cleaning & Preprocessing  
- Removed unnecessary columns such as Id  
- Encoded the target variable (Species) using LabelEncoding  
- Standardized numerical features using StandardScaler  

2. Train–Test Split  
- Split the dataset into training and testing sets (80–20 ratio)

3. KNN Model Building  
- Used KNeighborsClassifier from scikit-learn  
- Trained multiple KNN models using K values from 1 to 20  
- Selected the best K based on highest testing accuracy  

4. Model Evaluation  
Evaluated the model using  
- Accuracy score  
- Confusion matrix  
- Classification report (Precision, Recall, F1-score)

5. Decision Boundary Visualization  
- Visualized decision boundaries when the dataset has two features  
- Showed how KNN divides the feature space into regions

Key Insights  
- Small K values may lead to overfitting  
- Large K values smooth out decision boundaries  
- Normalization improves KNN performance significantly  
- Iris dataset is well-structured and achieves high accuracy with KNN  

Output  
A trained KNN classification model with  
- Best K value  
- Accuracy for different K values  
- Confusion matrix  
- Decision boundary visualization (if applicable)  
- Detailed evaluation report  

This completes Task 6 successfully.
