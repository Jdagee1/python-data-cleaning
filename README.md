# Titanic Dataset Data Cleaning Project

## Overview

This project demonstrates a complete **data cleaning workflow using Python and pandas**.  
The goal of this notebook is to take a raw dataset and prepare it for analysis by handling missing values, removing duplicates, and standardizing data fields.

Data cleaning is one of the most critical tasks in real-world data analytics, and this project highlights the fundamental techniques used by data analysts.

---

## Dataset

The dataset used in this project is the **Titanic passenger dataset**, which contains demographic and travel information for passengers aboard the RMS Titanic.

Typical columns include:

- passenger_id
- survived
- pclass
- name
- sex
- age
- fare
- embarked

The dataset intentionally contains missing values and inconsistencies, making it ideal for practicing data cleaning techniques.

---

## Tools Used

Python  
pandas  
NumPy  
Jupyter Notebook

---

## Data Cleaning Steps

The following cleaning operations were performed:

### 1. Inspect the dataset
Initial exploration included:

- previewing rows with `head()`
- checking dataset shape
- identifying missing values

### 2. Remove duplicate records
Duplicate rows were removed using:

```python
df.drop_duplicates()
