# Medical Appointment No-Show Dataset – Data Cleaning Project

## 📌 Overview

This project focuses on **cleaning and preparing the Medical Appointment No-Show dataset** (commonly sourced from Kaggle) for further analysis and machine learning tasks. The dataset contains information about patient appointments and whether patients showed up for their scheduled visits.

The notebook performs:

* Data loading
* Missing value analysis
* Data type separation (numerical vs categorical)
* Missing value treatment
* Dataset validation
* Export of a cleaned dataset

---

## 📂 Dataset Description

**Input File:** `KaggleV2-May-2016.csv`

### Columns:

* `PatientId` – Unique patient identifier
* `AppointmentID` – Unique appointment identifier
* `Gender` – Patient gender
* `ScheduledDay` – Date appointment was scheduled
* `AppointmentDay` – Actual appointment date
* `Age` – Patient age
* `Neighbourhood` – Location of the hospital
* `Scholarship` – Indicates if the patient is enrolled in a welfare program
* `Hypertension` – Hypertension condition (0/1)
* `Diabetes` – Diabetes condition (0/1)
* `Alcoholism` – Alcoholism condition (0/1)
* `Handcap` – Handicap status
* `SMS_received` – Whether SMS reminder was received
* `No-show` – Target variable (`Yes` / `No`)

---

## ⚙️ Tools & Libraries Used

* Python 3.x
* Pandas
* NumPy
* Matplotlib

---

## 🧹 Data Cleaning Steps

### 1. Data Loading

The dataset is loaded using Pandas and initial inspection is performed using `.head()`.

### 2. Missing Value Analysis

* Counted missing values per column
* Calculated percentage of missing values
* Result: **No missing values found in the dataset**

### 3. Feature Type Identification

* **Numerical Columns:** `int64`, `float64`
* **Categorical Columns:** `object`

### 4. Missing Value Handling Strategy

Although no missing values were found:

* Numerical columns were set to be filled using **median** if needed
* Categorical columns were set to be filled using **mode** if needed

(This ensures robustness for future datasets)

### 5. Column Threshold Check

* A threshold of **40% non-null values** was defined
* No columns were removed as all columns met the requirement

### 6. Dataset Validation

* Verified dataset structure using `df.info()`
* Final dataset shape: **(110,527 rows, 14 columns)**

---
ject is for **educational and academic purposes only**.
# elevate-labs-task-2
