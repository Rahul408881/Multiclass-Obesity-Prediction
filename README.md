# 🩺 Multiclass Obesity Prediction using LightGBM

<img width="1024" height="1024" alt="obesity" src="https://github.com/user-attachments/assets/fb415b9b-8ddb-44f1-8774-b40a4d53d861" />


This project focuses on predicting **obesity levels** in individuals based on demographic, lifestyle, and dietary attributes.  
We experimented with multiple machine learning models and found **LightGBM** to provide the best performance. 

---

## 📂 Repository Structure
- `multiclass_obesity.ipynb` → Jupyter Notebook with data preprocessing, feature engineering, model training, and evaluation.  
- `Multiclass Obesity Prediction (LightGBM).pdf` → Full project report.  
- `Multiclass_Obesity_Prediction_Presentation.pptx` → Summary slides for presentation.  
- `images/` → Visualizations (workflow, results, charts).  

---

## 🧪 Methodology
1. **Dataset**: 21,758 records with 17 features (demographic, lifestyle, dietary)  
   - Source: UCI / Kaggle Obesity Dataset  
   - Target variable: `NObeyesdad` (7 obesity categories)  
2. **Preprocessing**:  
   - One-hot encoding for categorical variables  
   - Min-Max normalization for numerical values  
   - BMI calculation as derived feature  
   - Outlier removal using IQR  
3. **Models Implemented**:  
   - Logistic Regression  
   - KNN  
   - SVM  
   - Naive Bayes  
   - Decision Tree  
   - Random Forest  
   - **LightGBM (final model)**  

---

## 📊 Results
| Model                  | Accuracy |
|-------------------------|----------|
| Logistic Regression     | 86.7%    |
| KNN                     | 80.8%    |
| SVM                     | 88.6%    |
| Decision Tree           | 88.7%    |
| Random Forest           | 89.2%    |
| **LightGBM**            | **90%+** |

✅ **LightGBM** was selected as the final model due to its balance of **accuracy, speed, and scalability**.  

---

## 🖼️ Visualizations
Include some plots in `images/` such as:  
- Feature importance (LightGBM)  
- Confusion matrix for final model  
- Training vs Validation accuracy curves  
- Class distribution  

