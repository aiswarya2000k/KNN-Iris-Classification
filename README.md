# K-Nearest Neighbors (KNN) Classification Using Iris Dataset

## 📌 Project Overview

This project implements the **K-Nearest Neighbors (KNN) algorithm** using Python and Machine Learning techniques to classify Iris flowers into three different species.

The model uses flower measurements to predict the species based on the nearest neighboring data points.

## 🎯 Objectives

- Understand and implement the KNN classification algorithm.
- Load and explore the Iris dataset.
- Split the dataset into training and testing data.
- Train a KNN classifier with K = 5.
- Evaluate the model using a confusion matrix and classification report.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Scikit-learn
- NumPy

## 📊 Dataset Description

The project uses the built-in Iris dataset available in Scikit-learn.

The dataset contains 150 flower samples with four features:

1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

### Target Classes

- 0 – Iris Setosa
- 1 – Iris Versicolor
- 2 – Iris Virginica

## ⚙️ Algorithm Used: K-Nearest Neighbors (KNN)

KNN is a supervised machine learning algorithm used for classification and regression.

It predicts the class of a new data point by identifying its nearest neighbors and selecting the most common class among them.

In this project, the number of neighbors (K) is set to 5.

## 🔄 Project Workflow

1. Import the required Python libraries.
2. Load the Iris dataset.
3. Separate features and target labels.
4. Split the dataset into training and testing sets (70:30).
5. Train the KNN classifier with K = 5.
6. Predict the test dataset.
7. Evaluate the model using a confusion matrix and classification report.

## 📈 Model Evaluation

The model is evaluated using:

- Confusion Matrix
- Precision
- Recall
- F1-Score
- Accuracy

### Result

The model achieved **100% accuracy** on the selected test dataset of 45 samples.

The confusion matrix shows that all 45 test samples were correctly classified.

*Note: This result applies to the particular train-test split used in this experiment and does not guarantee the same accuracy on every dataset.*

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required library:

```bash
pip install scikit-learn notebook
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `knn-iris-classification.ipynb`.
6. Run all the cells to execute the project.

## 📁 Project Files

- `knn-iris-classification.ipynb` – Contains the complete Python implementation of the KNN algorithm.

## 👩‍💻 Author

**K. Aiswarya**

GitHub: [aiswarya2000k](https://github.com/aiswarya2000k)

---

⭐ If you find this project useful, feel free to explore and learn from it!
