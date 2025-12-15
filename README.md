# 🚢 Titanic Survival Prediction

A complete end-to-end Data Science & Machine Learning project predicting passenger survival on the Titanic using exploratory data analysis, feature engineering, and supervised learning models.

---

## 📌 Project Overview

The Titanic disaster is one of the most well-known shipwrecks in history. This project analyzes passenger data to predict whether a passenger survived based on features like age, gender, ticket class, fare, and family size.

This project demonstrates a real-world data science workflow, including data cleaning, visualization, model building, and evaluation.

---

## 🎯 Objectives

- Explore and understand the Titanic dataset
- Perform Exploratory Data Analysis (EDA) to uncover patterns
- Clean and preprocess real-world, incomplete data
- Apply Machine Learning algorithms for classification
- Evaluate model performance with appropriate metrics

---

## 🗂️ Dataset

- **Source:** Kaggle Titanic Dataset  
- **Records:** 891 passengers  
- **Target Variable:** `Survived` (0 = No, 1 = Yes)  

### Key Features

| Feature   | Description                     |
|-----------|---------------------------------|
| `Pclass`  | Passenger class                 |
| `Sex`     | Gender                          |
| `Age`     | Age in years                    |
| `SibSp`   | Number of siblings/spouses aboard |
| `Parch`   | Number of parents/children aboard |
| `Fare`    | Ticket fare                     |
| `Embarked`| Port of embarkation             |

---

## 🔍 Exploratory Data Analysis (EDA)

- Survival distribution analysis  
- Gender-wise and class-wise survival comparison  
- Correlation analysis between features  
- Handling missing values (`Age`, `Embarked`)  
- Feature transformation and encoding  

Visualizations created with **Matplotlib & Seaborn**

---

## 📊 Visual Insights

### 1️⃣ Survival Distribution


<img width="795" height="579" alt="Screenshot 2025-12-16 032110" src="https://github.com/user-attachments/assets/8dddc59e-e1c1-4527-a242-13656bc697e2" />
*Shows overall survival rates on the Titanic.*

### 2️⃣ Survival by Gender

 <img width="772" height="570" alt="Screenshot 2025-12-16 032121" src="https://github.com/user-attachments/assets/5ae4b75d-bd22-495f-b5fd-0688fd43ec9c" />

*Females had a higher survival rate compared to males.*

### 3️⃣ Survival by Passenger Class

<img width="728" height="590" alt="Screenshot 2025-12-16 032136" src="https://github.com/user-attachments/assets/e2828e5c-3448-4df6-b565-6cab85111484" />
*First-class passengers were more likely to survive than second- or third-class.*

### 4️⃣ Age Distribution of Survivors

 <img width="732" height="589" alt="Screenshot 2025-12-16 032147" src="https://github.com/user-attachments/assets/03799108-d155-4306-8346-e51b66ff73ac" />
*Younger passengers had slightly higher survival chances.*

### 5️⃣ Fare vs Survival

*Passengers who paid higher fares were more likely to survive.*

### 6️⃣ Correlation Heatmap

<img width="690" height="549" alt="Screenshot 2025-12-16 032446" src="https://github.com/user-attachments/assets/93c26c13-76b8-4bd6-b38c-6e548fd8cf7b" />
*Shows the correlation between numerical features and survival.*

---

## 🧠 Machine Learning Models Used

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  

Models were trained and evaluated to identify the best-performing one.

---

## 📊 Model Evaluation

- Accuracy Score  
- Confusion Matrix  
- Classification Report  

**Suggested Visualization:**  
- Confusion matrix heatmap  
- Feature importance plot (for Random Forest)

---

## 🛠️ Tech Stack

### 🧪 Data Science & ML

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  

### 🧰 Tools

- Jupyter Notebook  
- Git & GitHub  

---

## 📁 Project Structure
Titanic-Survival-Prediction/
│── Task-1 Titanic Survival Prediction.ipynb
│── README.md

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/yamini2885/Titanic-Survival-Prediction
```

2. Navigate to the project directory:

```bash
cd Titanic-Survival-Prediction
```

3.Open the Jupyter Notebook:

```bash
jupyter notebook
```

4.Run all cells to view analysis and predictions.

---

## 📈 Results & Insights

- Female passengers had a significantly higher survival rate.  
- First-class passengers were more likely to survive.  
- Family size and fare influenced survival.  

These insights align with historical accounts of the disaster.

---

## 🌟 Key Learnings

- Handling missing and inconsistent real-world data.  
- Feature engineering improves model performance.  
- Data visualization aids decision-making.  
- Model comparison and evaluation techniques.

---

## 🔗 Project Link

📌 **GitHub Repository:** [https://github.com/yamini2885/Titanic-Survival-Prediction](https://github.com/yamini2885/Titanic-Survival-Prediction)

---

## 🙌 Acknowledgements

- Kaggle for the dataset  
- Open-source Python community

---

> 💡 *"Data is the new oil, but insight is the new gold."*

⭐ If you found this project interesting, feel free to star the repository!
