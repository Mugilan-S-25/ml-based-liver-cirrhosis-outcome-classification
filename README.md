# Multiclass Outcome Prediction for Liver Cirrhosis Patients

## 🧠 Machine Learning-Based Liver Cirrhosis Outcome Classification

This project applies machine learning techniques to classify liver cirrhosis patient outcomes—Censored, Liver Transplant, or Death—using Python. The notebook is designed to run on Google Colab, allowing execution without any local setup.

---

## 📌 Project Overview

The objective of this project is to:

- Analyze medical data of liver cirrhosis patients
- Perform data preprocessing, cleaning, and handle missing values
- Detect outliers and balance the classes
- Select important features using XGBoost feature importances
- Train a robust XGBoost machine learning model for multiclass prediction
- Evaluate model performance using accuracy, confusion matrices, and classification reports

The full workflow — from data preprocessing to model evaluation — is implemented in `cirrhosis.ipynb`.

Dataset Link: [Cirrhosis Patient Survival Prediction Dataset on UCI](https://archive.ics.uci.edu/dataset/878/cirrhosis+patient+survival+prediction+dataset-1)

---

## 🚀 How to Run the Project (Google Colab)

1. Upload `cirrhosis.csv` into your Google Drive.
2. Open Google Colab.
3. Click **File → Upload notebook**.
4. Upload `cirrhosis.ipynb`.
5. Update the path to your CSV file in the notebook if necessary.
6. Click **Runtime → Run all**.
7. Give permissions to Google Colab to access your Google Drive.

---

## 📂 Project Structure

├── cirrhosis.ipynb       
├── cirrhosis.csv          
├── README.md            

---

## 🛠️ Technologies Used

- Python  
- Google Colab  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn
- XGBoost
- Imbalanced-learn (imblearn)

---

## 🔍 Workflow

1. **Import required libraries**
2. **Load the dataset**
3. **Data Preprocessing**
   - Handle missing values using Median Imputer
   - Encode categorical variables safely
   - Feature scaling using StandardScaler
4. **Outlier Detection** using Isolation Forest
5. **Class Balancing** using RandomOverSampler
6. **Train-Test Split**
7. **Feature Selection** based on XGBoost feature importances
8. **Model Training** using XGBoost Classifier (Multiclass Softprob)
9. **Model Evaluation**
   - Accuracy (~92.4%)
   - Confusion Matrix
   - Classification Report (Precision, Recall, F1-Score)

---

## 📊 Model Evaluation Metrics

The final XGBoost model is evaluated using:

- Accuracy score (0.9242)
- Precision, Recall, and F1-score for each class (Censored, Transplant, Death)
- Confusion matrix (plotted as a seaborn heatmap)

---

## 💡 Requirements

No installation is required when using Google Colab.

If running locally, install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn
```

---

## 📈 Future Improvements

- Deploy as a web application using Streamlit or Flask
- Add real-time user input prediction

---

## 👨‍💻 Author

Mugilan S 
Machine Learning Project
