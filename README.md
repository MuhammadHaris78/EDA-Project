# EDA-Project
##  Handling Missing Values and Outliers

##  Overview

This project focuses on analyzing a dataset to identify and handle **missing values** and **outliers** using Python in a Google Colab environment. It demonstrates practical data preprocessing techniques essential for data science and machine learning workflows.

---

##  Objectives

* Load and explore the dataset
* Identify missing values and calculate their percentages
* Handle missing data using appropriate strategies
* Detect and analyze outliers
* Apply techniques to reduce the impact of outliers
* Visualize data distributions and relationships

---

##  Dataset

The dataset used in this project is a CSV file (`bus fare dataset.csv`) containing features such as:

* Age
* Fare
* Cabin
* Sex
* Embarked
* Passenger Class (Pclass)

---

##  Data Exploration

* Checked dataset shape and structure
* Analyzed data types and descriptive statistics
* Explored categorical and numerical features
* Identified unique values and distributions

---

##  Missing Values Handling

### Key Findings:

* **Cabin** → ~78% missing values → dropped
* **Age** → missing values → imputed using **median** (skewed distribution)
* **Fare** → analyzed and considered for mode imputation due to high frequency of one value

### Techniques Used:

* Median imputation for continuous skewed data
* Mode consideration for categorical/high-frequency values


---

##  Outlier Detection

Outliers were detected using:

* **Box plots**
* **IQR (Interquartile Range) method**

### Observations:

* Significant outliers in **Fare**
* Minor outliers in **Age**

---

##  Outlier Treatment

* Applied **clipping (Winsorization)** to limit extreme values
* Reduced the impact of outliers in:

  * Age
  * Fare

---

##  Data Visualization

The following visualizations were used:

* Histograms (distribution analysis)
* Box plots (outlier detection)
* Scatter plots (feature relationships)
* Bar charts (categorical distributions)

---

##  Key Insights

* The **Cabin** column is not useful due to excessive missing data
* **Fare** contains extreme values that can distort analysis
* **Age** distribution is skewed and better handled using median
* Categorical features like **Embarked** and **Pclass** show meaningful distributions

---

##  Final Preprocessing Steps

* Dropped `Cabin` column
* Filled missing values in `Age` using median
* Clipped extreme values in `Fare` and `Age`
* Checked for duplicate records

---

##  How to Run

1. Open the notebook in Google Colab
2. Upload the dataset (`bus fare dataset.csv`)
3. Run all cells sequentially

---

##  Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
---

##  Future Improvements

* Apply advanced imputation techniques (e.g., KNN imputation)
* Perform feature engineering
* Use the cleaned dataset for machine learning models
* Automate preprocessing pipeline

---

##  Contributing

Feel free to fork this repository and submit improvements or suggestions.
