# 🏦 Loan Prediction System – End-to-End ML Project with Flask Deployment

This project implements a complete **Loan Approval Prediction System** using machine learning and Flask. It includes data preprocessing, training multiple ML models, saving the best model, and deploying a web application that allows users to get real-time predictions.


![Website Screenshot](snippets/website/website_page-0001.jpg)

---

## 🧰 Technologies Used

- **Backend**: Python, Flask
- **Data Science**: pandas, numpy, seaborn, matplotlib, scikit-learn
- **Model Persistence**: pickle
- **Frontend**: HTML (Jinja2 Templates)
- **Deployment**: Localhost (Flask Dev Server)

---

## 📁 Project Structure

```
Loan-Prediction-ML/
│
├── Dataset/
│   └── Data.csv
├── templates/
│   ├── index.html          # Input form for loan application
│   └── result.html         # Displays prediction result
├── model.pkl               # Saved trained model (Random Forest)
├── main.py                 # ML model training and export
├── app.py                  # Flask app for user interaction
└── README.md               # Project documentation
```

---

## 📌 Key Features

✅ Complete pipeline from raw data to deployed model  
✅ Handles missing values, outliers, and feature encoding  
✅ Trains and tunes 8 classifiers with evaluation  
✅ Saves best model using `pickle`  
✅ Flask web interface for predictions  
✅ Clean separation of concerns (EDA, Modeling, Deployment)

---

## 🔍 1. Data Processing & Model Training (`main.py`)

### Major Steps:
- Load and explore dataset (`Data.csv`)
- Visualize with `seaborn` and `matplotlib`
- Impute missing values
- One-hot encode categorical variables (with dummy trap handling)
- Outlier detection and removal using IQR
- Square root transform skewed features
- Scale features using `MinMaxScaler`
- Train/test split (80/20)
- Train 8 classifiers using `GridSearchCV` and `RandomizedSearchCV`:
  - Decision Tree, Random Forest, GaussianNB, BernoulliNB
  - Logistic Regression, Ridge Classifier, MLP, KNN
- Save best-performing model (`model.pkl`)

---

## 🌐 2. Web Application (`app.py`)

### Routes:
- `/` → Loads `index.html` form
- `/predict` → Processes input, runs model, displays result

### How it Works:
1. Loads `model.pkl`
2. Accepts user input via form
3. Extracts and preprocesses input features
4. Predicts using trained model
5. Renders `result.html` with prediction: **Approved** or **Rejected**

---

## 🖼️ 3. Frontend Templates

### `index.html` (form)
- Fields: ApplicantIncome, CoapplicantIncome, LoanAmount, etc.
- Must align with feature names in `app.py`

### `result.html`
- Displays result: "Loan Approved" or "Loan Rejected"

---

## 🛠️ Installation & Running Locally

### 1. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn flask termcolor
```

### 2. Train and Save Model

```bash
python main.py
```

This generates `model.pkl`.

### 3. Run Flask App

```bash
python app.py
```

Open your browser and visit: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 🚀 Future Improvements

- Deploy with Docker or on cloud platforms (Heroku, AWS, etc.)
- Add model interpretability (SHAP, LIME)
- Improve UI with CSS/JS frameworks
- Add logging and exception handling

---

## 📌 Notes

- Ensure form fields in `index.html` exactly match feature names in `app.py`.
- Outlier removal and transformation help improve model performance.

---

## 👨‍💻 Author

Built by Muhammad Ali 

---

