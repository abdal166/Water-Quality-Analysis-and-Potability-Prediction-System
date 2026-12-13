# Water Quality Analysis and Potability Prediction System

## Project Overview

This project focuses on analyzing water quality measurements and predicting water potability using data science techniques. It uses a public Water Potability dataset to explore water-quality parameters, identify patterns, examine missing values, and develop a classification approach.

The main goal is to understand the relationship between water-quality measurements and the potability label (whether a water sample is classified as potable or not potable).

**Note:** This project is an educational analytical prototype. Its predictions are not a replacement for certified laboratory water testing.

## Project Objectives

- Analyze water quality data using Python.
- Perform data cleaning and preprocessing.
- Identify missing values, duplicates, and potential outliers.
- Perform Exploratory Data Analysis (EDA).
- Visualize water quality patterns and relationships.
- Develop a machine learning classification model to predict potability.
- Evaluate model performance using appropriate classification metrics.

## Dataset Information

The project uses the publicly available **Water Potability Dataset** published by Aditya Kadiwal on Kaggle.

**Dataset Link:** https://www.kaggle.com/datasets/adityakadiwal/water-potability

The dataset contains:
- 3,276 records
- 9 water quality measurement features
- 1 target variable (Potability)

### Dataset Features

| Feature | Description |
|---|---|
| pH | Measures acidity or alkalinity |
| Hardness | Measures water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramine concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity |
| Organic_carbon | Organic carbon concentration |
| Trihalomethanes | Trihalomethanes concentration |
| Turbidity | Measures water cloudiness |
| Potability | 0 = Not Potable, 1 = Potable |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
Water-Quality-Analysis/
│
├── data/
│   └── water_potability.csv
│
├── notebooks/
│   └── water_quality_analysis.ipynb
│
├── src/
│   └── (Python source code)
│
├── reports/
│   └── figures/
│
├── README.md
│
└── requirements.txt
```

## Project Methodology

1. **Data Acquisition:** Obtain the public water potability dataset from Kaggle.
2. **Data Understanding:** Explore the dataset structure, features, and target variable.
3. **Data Cleaning:** Identify missing values, duplicates, and potential outliers.
4. **Exploratory Data Analysis:** Use statistical summaries and visualizations to understand the data.
5. **Data Preprocessing:** Prepare the dataset for machine learning.
6. **Classification:** Develop a model to predict water potability.
7. **Evaluation:** Evaluate model performance using precision, recall, F1-score, confusion matrix, and balanced accuracy.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### 2. Open the Project Folder

```bash
cd Water-Quality-Analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open the notebook inside the `notebooks/` folder and execute the cells in order.

**Dataset Note:** Download the CSV from the Kaggle link above and place it inside the `data/` folder if it is not included in the repository.

## Expected Outcomes

- Better understanding of water quality measurements.
- Identification of missing values and data-quality issues.
- Visual representation of water quality distributions and relationships.
- A baseline machine learning classification approach.
- Evaluation of the model's ability to classify water samples using the dataset labels.

## Limitations

- The dataset does not provide complete information about sampling locations and collection dates.
- Some water-quality measurements contain missing values.
- The dataset's potability labels cannot be independently verified from the supplied CSV.
- Model predictions cannot guarantee that water is safe for human consumption.

## Team Members

**Department:** Software Engineering  
**Batch:** SE-24  
**University:** National University of Technology (NUTECH)

1. Mudassir Khan
2. Maid Ali
3. Abdal Haider
4. Zeeshan Afridi

## References

1. Kadiwal, A. (n.d.). [Water Potability Dataset – Kaggle](https://www.kaggle.com/datasets/adityakadiwal/water-potability)
2. [Pandas Documentation](https://pandas.pydata.org/docs/)
3. [NumPy Documentation](https://numpy.org/doc/)
4. [Matplotlib Documentation](https://matplotlib.org/stable/)
5. [Seaborn Documentation](https://seaborn.pydata.org/)
6. [Scikit-learn Documentation](https://scikit-learn.org/stable/)

---

**Project:** Water Quality Analysis and Potability Prediction System  
**Course:** Data science   
**Batch:** SE-24
