# Task 6: K-Nearest Neighbors (KNN) Classification

## 🎯 Objective
Implement and understand the K-Nearest Neighbors algorithm for classification using the Iris dataset. Explore how the value of **K** affects accuracy, and visualize the results.

## 🛠 Tools Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 📂 Dataset
**Iris Dataset** (built-in in scikit-learn)  
Features: 4 flower measurements  
Target: Flower species (Setosa, Versicolor, Virginica)

## 🗂 Steps Performed
1. **Load the dataset** using scikit-learn's `load_iris()` function.
2. **Preprocess**: Normalize features using `StandardScaler` for accurate distance calculations.
3. **Train-Test Split**: 80% training, 20% testing.
4. **Model Training**: Fit KNN models for different K values (1–20).
5. **Model Evaluation**: Accuracy, confusion matrix, classification report.
6. **Best K Selection**: Choose the K value with highest accuracy.
7. **Cross-validation**: Validate stability of the model.
8. **Visualization**: Plot accuracy vs K to observe trends.

## 🔍 Insights
- Lower K values (e.g., 1 or 3) can lead to overfitting.
- Higher K values smooth decision boundaries but may underfit.
- The best K value for this dataset was **K = 5**.
- Standardizing features improved performance.

## 📈 Final Output
**Final Model Evaluation**  
- **Best K**: **5**  
- **Accuracy**: **1.0000 (100%)**

**Confusion Matrix:**
# Task 6: K-Nearest Neighbors (KNN) Classification

## 🎯 Objective
Implement and understand the K-Nearest Neighbors algorithm for classification using the Iris dataset. Explore how the value of **K** affects accuracy, and visualize the results.

## 🛠 Tools Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 📂 Dataset
**Iris Dataset** (built-in in scikit-learn)  
Features: 4 flower measurements  
Target: Flower species (Setosa, Versicolor, Virginica)

## 🗂 Steps Performed
1. **Load the dataset** using scikit-learn's `load_iris()` function.
2. **Preprocess**: Normalize features using `StandardScaler` for accurate distance calculations.
3. **Train-Test Split**: 80% training, 20% testing.
4. **Model Training**: Fit KNN models for different K values (1–20).
5. **Model Evaluation**: Accuracy, confusion matrix, classification report.
6. **Best K Selection**: Choose the K value with highest accuracy.
7. **Cross-validation**: Validate stability of the model.
8. **Visualization**: Plot accuracy vs K to observe trends.

## 🔍 Insights
- Lower K values (e.g., 1 or 3) can lead to overfitting.
- Higher K values smooth decision boundaries but may underfit.
- The best K value for this dataset was **K = 5**.
- Standardizing features improved performance.

## 📈 Final Output
**Final Model Evaluation**  
- **Best K**: **5**  
- **Accuracy**: **1.0000 (100%)**

**Confusion Matrix:**
# Task 6: K-Nearest Neighbors (KNN) Classification

## 🎯 Objective
Implement and understand the K-Nearest Neighbors algorithm for classification using the Iris dataset. Explore how the value of **K** affects accuracy, and visualize the results.

## 🛠 Tools Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 📂 Dataset
**Iris Dataset** (built-in in scikit-learn)  
Features: 4 flower measurements  
Target: Flower species (Setosa, Versicolor, Virginica)

## 🗂 Steps Performed
1. **Load the dataset** using scikit-learn's `load_iris()` function.
2. **Preprocess**: Normalize features using `StandardScaler` for accurate distance calculations.
3. **Train-Test Split**: 80% training, 20% testing.
4. **Model Training**: Fit KNN models for different K values (1–20).
5. **Model Evaluation**: Accuracy, confusion matrix, classification report.
6. **Best K Selection**: Choose the K value with highest accuracy.
7. **Cross-validation**: Validate stability of the model.
8. **Visualization**: Plot accuracy vs K to observe trends.

## 🔍 Insights
- Lower K values (e.g., 1 or 3) can lead to overfitting.
- Higher K values smooth decision boundaries but may underfit.
- The best K value for this dataset was **K = 5**.
- Standardizing features improved performance.

## 📈 Final Output
**Final Model Evaluation**  
- **Best K**: **5**  
- **Accuracy**: **1.0000 (100%)**

**Confusion Matrix:**
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]

**Classification Report:**
| Class       | Precision | Recall | F1-Score | Support |
|-------------|-----------|--------|----------|---------|
| Setosa      | 1.00      | 1.00   | 1.00     | 10      |
| Versicolor  | 1.00      | 1.00   | 1.00     | 9       |
| Virginica   | 1.00      | 1.00   | 1.00     | 11      |
| **Accuracy**|           |        | **1.00** | 30      |
| **Macro Avg**| 1.00     | 1.00   | 1.00     | 30      |
| **Weighted Avg**| 1.00  | 1.00   | 1.00     | 30      |

---

## 📌 What You'll Learn
- Instance-based learning concept
- Euclidean distance in classification
- Bias-variance tradeoff in KNN
- Importance of feature scaling
