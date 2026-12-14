# CellPhone-Price-Prediction
Machine Learning project to predict mobile phone price ranges using smartphone specifications such as RAM, battery power, internal memory, and other features. Built using Python and Machine Learning algorithms.
# 📱 Cellphone Price Range Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the price range of mobile phones using Machine Learning techniques.

The main objective is to analyze different mobile phone specifications, such as RAM, battery power, internal memory, screen resolution, and connectivity features, to predict the appropriate price category.

This project helps a new mobile company understand how smartphone specifications influence market price ranges and supports better product pricing decisions.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand relationships between mobile specifications and price ranges.
- Clean and preprocess the dataset.
- Build and evaluate multiple Machine Learning models.
- Compare model performance.
- Identify important features affecting mobile phone prices.
- Select the best-performing model for production.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Machine Learning

## 📂 Dataset Description

The dataset contains 2,000 mobile phone records with 20 input features and one target variable.

### Important Features

- Battery Power
- RAM
- Internal Memory
- Mobile Weight
- Front Camera
- Primary Camera
- Pixel Height
- Pixel Width
- Screen Height
- Screen Width
- Bluetooth
- Wi-Fi
- 3G and 4G Connectivity
- Number of Cores
- Talk Time

### Target Variable

`price_range`

The target variable contains four categories:

- 0 – Low Cost
- 1 – Medium Cost
- 2 – High Cost
- 3 – Very High Cost

## ⚙️ Machine Learning Algorithms

The project compares multiple Machine Learning algorithms, including:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. K-Nearest Neighbors (KNN)
4. Decision Tree
5. Random Forest
6. Extra Trees Classifier
7. Gradient Boosting
8. Gaussian Naive Bayes

Hyperparameter tuning and cross-validation are used to improve model performance.

## 📊 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Preprocessing
6. Feature Analysis
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Feature Importance Analysis
11. Model Selection
12. Final Prediction

## 🏆 Model Performance

Tuned Logistic Regression is selected as the recommended production model.

The notebook reports approximately:

- Cross-validation accuracy: 96%
- Test accuracy: 98%

RAM is identified as the most important feature influencing mobile phone price range, followed by battery power and screen resolution.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/PRCP-1009-CellphonePrice.git
```

### Step 2: Navigate to the Project Folder

```bash
cd PRCP-1009-CellphonePrice
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open `PRCP-1009-CellphonePrice.ipynb` and execute the notebook cells.

**Dataset requirement:** Place `datasets_11167_15520_train.csv` inside the project directory before running the notebook.

## 📈 Business Applications

- Predict mobile phone price categories.
- Understand the impact of RAM and battery power on pricing.
- Support smartphone product planning.
- Compare mobile specifications across price categories.
- Help companies make data-driven pricing decisions.

## 🔮 Future Improvements

- Develop a web application using Flask or Streamlit.
- Add real-time mobile price range prediction.
- Include more recent smartphone datasets.
- Improve predictions using additional features.
- Deploy the trained model using cloud services.

## 👨‍💻 Author

**Somanath B**

B.Tech – Computer Science and Engineering (AI & ML)

**Project:** PRCP-1009 – Cellphone Price Range Prediction

## 📜 License

This project is intended for educational and learning purposes.
