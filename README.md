# Stress Level Prediction using Machine Learning

## 📌 Overview

Stress is a significant factor affecting the mental and physical well-being of individuals. This project presents a machine learning-based web application that predicts stress levels using user-provided data. The system utilizes a **Random Forest** model trained on the SaYoPillow dataset to analyze stress-related attributes and generate predictions.

The application is built using **Python**, **Flask**, and **Machine Learning**, providing an interactive web interface for uploading data and viewing prediction results.

---

## 🎯 Objectives

* Predict stress levels using machine learning techniques.
* Provide a user-friendly web interface for stress analysis.
* Enable CSV-based data upload and prediction.
* Visualize prediction results and model performance.
* Assist in identifying stress levels through data-driven analysis.

---

## 🛠️ Technologies Used

* Python
* Flask
* Machine Learning
* Random Forest Algorithm
* Pandas
* NumPy
* Scikit-learn
* HTML
* CSS
* JavaScript
* Bootstrap

---

## 🤖 Machine Learning Model

### Random Forest

The project uses the **Random Forest** algorithm for stress level prediction. Random Forest is an ensemble learning method that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

**Advantages:**

* High prediction accuracy
* Robust performance on large datasets
* Handles complex relationships between features
* Reduces overfitting through ensemble learning

---

## 📊 Dataset

The model is trained using the **SaYoPillow Dataset**, which contains various stress-related parameters used for predicting stress levels.

Dataset Location:

```text
model/DATASET/SaYoPillow.csv
```

---

## ⚙️ Features

* User Authentication Interface
* CSV File Upload
* Stress Level Prediction
* Prediction Dashboard
* Performance Analysis
* Interactive Web Interface
* Visualization of Results

---

## 📊 Prediction Output

The system analyzes the uploaded input data and predicts the stress level of an individual using the trained Random Forest model. Based on the prediction, the stress level is classified into one of the following categories:

* **Low / Normal**
* **Medium Low**
* **Medium**
* **Medium High**
* **High**

The prediction results are displayed through the web interface, allowing users to quickly assess the stress level associated with the provided data.


## 📂 Project Structure

```text
Stress-Level-Prediction/
│
└── stress prediction/
    └── code/
        │   Accuracy.txt
        │   app1.py
        │   requirements.txt
        │   stress.pkl
        │   upload.csv
        │
        ├── model/
        │   │   stress.ipynb
        │   │   stress.pkl
        │   │
        │   └── DATASET/
        │       └── SaYoPillow.csv
        │
        ├── static/
        │   │   download.png
        │   │
        │   └── assets/
        │       ├── css/
        │       ├── fonts/
        │       ├── img/
        │       └── js/
        │
        ├── templates/
        │   │   chart.html
        │   │   index.html
        │   │   login.html
        │   │   performance.html
        │   │   prediction.html
        │   │   preview.html
        │   │   upload.html
        │
        └── test_data/
            └── test.csv
```

---

## 📄 File Description

| File/Folder      | Description                        |
| ---------------- | ---------------------------------- |
| app1.py          | Main Flask application             |
| stress.pkl       | Trained Random Forest model        |
| requirements.txt | Python dependencies                |
| Accuracy.txt     | Model performance details          |
| upload.csv       | Uploaded data for prediction       |
| stress.ipynb     | Model training notebook            |
| SaYoPillow.csv   | Dataset used for training          |
| templates        | HTML pages for the application     |
| static           | CSS, JavaScript, images, and fonts |
| test_data        | Sample test dataset                |

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/SriCharan-23/stress-level-prediction.git
```

### Navigate to the Project Directory

```bash
cd stress-level-prediction
```

### Install Required Packages

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Start the Flask application:

```bash
python app1.py
```

After running the application, open your browser and visit:

```text
http://127.0.0.1:5000/
```

---

## 📈 Workflow

1. Load the trained Random Forest model.
2. Upload the input CSV file.
3. Process the uploaded data.
4. Generate stress level predictions.
5. Display results through the web interface.
6. View performance and visualization dashboards.

---

## 🖥️ Application Pages

* Home Page
* Login Page
* Upload Page
* Prediction Page
* Performance Analysis Page
* Chart Visualization Page
* Preview Page

---

## 🔮 Future Enhancements

* Real-time stress monitoring.
* Deep learning-based prediction models.
* Mobile application integration.
* Personalized stress management recommendations.
* Cloud deployment and scalability improvements.

---

## 👨‍💻 Author

**Sri Charan**

GitHub: https://github.com/SriCharan-23

---

## 📜 License

This project is intended for educational and research purposes.

---

## ⭐ Support

If you find this project useful:

* Star the repository ⭐
* Fork the repository 🍴
* Share it with others 🚀

Your support is greatly appreciated.
