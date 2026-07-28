# Salary Prediction using Simple Linear Regression

A simple machine learning project that uses **Simple Linear Regression** to model the relationship between years of experience and salary.

## 📌 Problem Statement

Write a Python program using scikit-learn to perform simple linear regression on a dataset with one independent variable (X) and one dependent variable (y), then visualize the fitted regression line against the training data.

## 📊 Dataset

`Salary_Data.csv` contains 30 records with the following columns:

| Column | Description |
|---|---|
| `YearsExperience` | Independent variable — years of professional experience |
| `Salary` | Target variable — annual salary |

## 🛠️ Tech Stack

- Python 3
- [numpy](https://numpy.org/) & [pandas](https://pandas.pydata.org/) – data loading & manipulation
- [matplotlib](https://matplotlib.org/) – visualization
- [scikit-learn](https://scikit-learn.org/) – train/test split, Linear Regression

## 📦 Installation

Clone the repository and install the required dependencies:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install numpy pandas matplotlib scikit-learn
```

## 🚀 Usage

Open and run `salary linear regression.ipynb` in Jupyter Notebook or Jupyter Lab:

```bash
jupyter notebook "salary linear regression.ipynb"
```

Run the cells in order. The notebook will:

1. Load the dataset and display it
2. Separate features (X) and target (y)
3. Split the data into training (80%) and testing (20%) sets
4. Train a `LinearRegression` model on the training set
5. Predict the salary values for the test set and print actual vs. predicted results
6. Plot the training data (yellow scatter points) with the fitted regression line (purple) overlaid, along with title and axis labels

## 📈 Model

The model uses scikit-learn's `LinearRegression` to fit a straight line that best captures the relationship between years of experience and salary.

## 📂 Project Structure

```
.
├── Salary_Data.csv                  # Dataset
├── salary linear regression.ipynb    # Main notebook with the full workflow
└── README.md                          # Project documentation
```

## 📄 License

This project is open source and available for personal or educational use.
