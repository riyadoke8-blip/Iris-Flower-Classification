# Iris Flower Classification 🌸

## 📌 Project Overview
This project is based on Machine Learning. It predicts the species of an Iris flower using its physical measurements.

The model classifies flowers into three categories:
- Setosa
- Versicolor
- Virginica

## 🎯 Objective
The main objective is to build a Machine Learning classification model that identifies the species of an Iris flower based on sepal length, sepal width, petal length, and petal width.

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📊 Dataset Information
The Iris dataset is directly imported from `sklearn.datasets.load_iris()`.

Dataset details:
- Total samples: 150
- Total features: 4
- Number of species: 3
- Missing values: 0

### Input Features
1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

### Target Classes
1. Setosa
2. Versicolor
3. Virginica

## 🔍 Project Workflow

1. Imported the required Python libraries.
2. Loaded the Iris dataset.
3. Performed Exploratory Data Analysis (EDA).
4. Checked dataset shape, data types, missing values, and descriptive statistics.
5. Created pairplots, boxplots, and scatter plots.
6. Studied feature selection.
7. Split the dataset into 80% training and 20% testing data.
8. Trained three Machine Learning classification models.
9. Evaluated the models using accuracy, precision, recall, F1-score, and confusion matrix.
10. Compared model performance.
11. Tested the model using new flower measurements.

## 🤖 Machine Learning Algorithms

The following classification algorithms were used:

- Logistic Regression
- K-Nearest Neighbours (KNN)
- Decision Tree Classifier

## 📈 Model Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| KNN | 93.33% |
| Decision Tree | 93.33% |

All three models achieved the same accuracy on the test dataset.

## 💻 How to Run This Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### 2. Open the project folder

```bash
cd RiyaDoke_Task1
```

### 3. Install required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open and run

Open `RiyaDoke_Task1.ipynb` and run all cells.

## 🔮 Sample Prediction

The model was tested with new flower measurements:

- Sepal Length: 5.1 cm
- Sepal Width: 3.5 cm
- Petal Length: 1.4 cm
- Petal Width: 0.2 cm

**Predicted Species: Setosa**

## 📝 Conclusion

This project demonstrates the use of Machine Learning classification algorithms to identify Iris flower species.

Through this project, I learned about data preprocessing, Exploratory Data Analysis, data visualization, model training, and model evaluation.

The three trained models achieved 93.33% accuracy on the test dataset.

## 👩‍💻 Author

Riya Doke

AI & DS Engineering Student

## 📌 Project Information

Task: Task 1 – Iris Flower Classification

Organization: Oasis Infobyte

Domain: Data Science / Machine Learning
