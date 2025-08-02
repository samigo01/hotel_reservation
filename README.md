
# 🏨 Hotel Reservation Cancellation Prediction – Machine Learning Project

## 📌 Overview

This machine learning project focuses on predicting whether a hotel reservation will be canceled or not based on various booking-related features. It leverages classification models to assist hotel managers in making data-driven decisions to minimize no-shows and improve revenue management.

---

## 🎯 Objective

To develop a predictive model that classifies whether a hotel booking will be honored or canceled, using customer and reservation details.

---

## 📊 Dataset

- **Source**: [Kaggle Hotel Booking Demand Dataset](https://www.kaggle.com/jessemostipak/hotel-booking-demand)
- **Features Include**:
  - Booking details (lead time, arrival date, stays, etc.)
  - Customer info (country, deposit type, previous cancellations)
  - Target: `is_canceled` (0 = not canceled, 1 = canceled)

---

## 🔍 Workflow

### 1. Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Feature scaling and transformation

### 2. Exploratory Data Analysis (EDA)
- Visual analysis of key trends (e.g., cancellations by month, deposit type)
- Correlation heatmaps and class balance

### 3. Model Building
- Applied classifiers such as:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
- Performance metrics: Accuracy, Precision, Recall, F1-Score

### 4. Evaluation
- Confusion Matrix and ROC-AUC curve
- Feature importance analysis

---

## ✅ Results

- Identified top predictors of cancellation such as lead time and deposit type
- Achieved high recall on cancellation detection to help reduce booking risks

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - pandas, numpy
  - matplotlib, seaborn
  - scikit-learn

---

## 📁 Repository Structure

```
hotel-reservation-prediction/
│
├── Hotel_Reservation_Project.ipynb    # Main Notebook
├── README.md                          # Project documentation
└── requirements.txt                   # Python dependencies
```

---

## 📬 Contact

For queries or contributions:

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This project is for academic and learning purposes only. Dataset used is publicly available and anonymized.

---
