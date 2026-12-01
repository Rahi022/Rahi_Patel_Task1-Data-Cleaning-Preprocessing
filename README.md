
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=190&section=header&text=DATA%20CLEANING%20%26%20PREPROCESSING&fontSize=27&fontColor=FFFFFF&fontAlignY=38&desc=Internship%20Task%201%20%7C%20Python%20%26%20Pandas&descAlignY=62&descSize=16" width="100%"/>

<h2>📊 WhatsApp Reviews — Data Quality Pipeline</h2>

<p>
A practical data preparation project focused on cleaning, standardizing and validating user review data for downstream analysis.
</p>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-FA0F00?style=for-the-badge&logo=jupyter&logoColor=white"/>

<br/>

<img src="https://img.shields.io/badge/Task-01-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/Status-Notebook%20Executed-22C55E?style=flat-square"/>
<img src="https://img.shields.io/badge/Domain-Data%20Science-22D3EE?style=flat-square"/>

</div>

---

## 🎯 Project Overview

This project focuses on preparing raw WhatsApp user reviews for reliable downstream analysis through a structured data-cleaning and preprocessing workflow.

Using Python, Pandas and NumPy, I inspected the dataset, identified repeated review text, removed unnecessary identifiers, standardized text values, converted date formats, handled extreme helpful-count values and applied data-quality validation checks.

**The objective was to transform an inconsistent raw review dataset into a structured and validated dataset suitable for further analytical work.**

## 📈 Dataset at a Glance

| Dataset Attribute | Details |
|---|---|
| Dataset | WhatsApp User Reviews |
| Input records | 5,400 (notebook execution) |
| Original columns | 5 |
| Unique review IDs | 5,400 |
| Repeated review texts | 377 |
| Review rating | 1–5 |
| Date information | Review timestamps |
| Output format | CSV |

### Original Dataset Schema

| Column | Description | Data Type |
|---|---|---|
| `review_id` | Unique review identifier | Object |
| `rating` | User rating | Integer |
| `review_text` | Written user feedback | Object |
| `review_date` | Date and time of review | Object |
| `helpful` | Helpful votes received | Integer |

---

## ⚙️ What I Built

### 01. Data Ingestion & Exploration

Loaded the raw CSV using Pandas and performed initial data inspection through dataset shape, column information, data types, sample records and descriptive statistics.

**Outcome:** Established the original dataset structure, identified 5 columns and inspected data completeness and value distributions before applying transformations.

### 02. Duplicate Detection & Removal

Checked for exact duplicate rows and duplicate review text values. Although no exact duplicate rows were detected, 377 repeated review texts were identified and removed using `drop_duplicates()`, retaining the first occurrence.

**Outcome:** Reduced the review-text entries from 5,400 to 5,023 unique entries, approximately 6.98% fewer entries at this stage.

### 03. Column Management

Removed `review_id` because it was an identifier rather than an analytical feature required by this preprocessing workflow.

**Outcome:** Reduced the working schema from 5 columns to 4 analytical columns.

### 04. Date Type Conversion

Converted `review_date` from object/string format into Pandas `datetime64[ns]` using `pd.to_datetime()` with invalid-value coercion.

**Outcome:** Made the date field available in a standard datetime representation for potential time-based analysis.

### 05. Text Standardization

Applied lowercase conversion and whitespace trimming to `review_text`. Used regular-expression-based replacement to remove characters outside word and whitespace categories, including punctuation and emoji characters.

**Outcome:** Standardized review text into a more consistent format for subsequent text-processing workflows.

### 06. Outlier Treatment Using IQR

Investigated extreme values in the `helpful` column. The initial descriptive statistics showed a maximum value of 248,962.

Applied the Interquartile Range (IQR) method to calculate the upper limit:

`Upper Limit = Q3 + 1.5 × IQR`

Values exceeding this threshold were capped at the calculated upper limit using NumPy.

**Outcome:** Applied an upper-bound treatment to extreme helpful-count values while retaining the records.

### 07. Data Quality Validation

Implemented assertion-based validation checks after preprocessing:

- Verified that no duplicate rows remained.
- Verified that no missing values remained.
- Used automated assertions to stop execution when the validation conditions were not met.

**Outcome:** Both validation assertions passed in the recorded notebook execution.

### 08. Cleaned Dataset Export

Exported the final DataFrame using Pandas `to_csv()` with the index excluded.

**Output file:** `cleaned_reviews_data.csv`

The CSV is generated when the notebook is successfully executed; it is not currently included as a committed output in this repository.

---

## 📊 Measurable Results

<div align="center">

| Metric | Recorded Result |
|:---|---:|
| Initial dataset records | **5,400** |
| Original dataset columns | **5** |
| Exact duplicate rows | **0** |
| Repeated review texts removed | **377** |
| Unique review texts remaining | **5,023** |
| Reduction in review-text entries | **6.98%** |
| Working columns after transformation | **4** |
| Missing values at initial inspection | **0** |
| Final validation assertions | **2 passed** |

</div>

**Overall contribution:** Implemented an eight-stage preprocessing workflow that reduced repeated review-text entries, standardized the dataset structure and added automated data-quality checks before CSV export.

---

## 🧰 Technology Stack

| Technology | Application |
|---|---|
| Python | Core implementation |
| Pandas | Data ingestion, transformation, duplicate removal and CSV export |
| NumPy | IQR-based outlier capping |
| Jupyter Notebook | Interactive implementation and execution |

---

## 📁 Repository Structure

```text
Rahi_Patel_Task1-Data-Cleaning-Preprocessing/
│
├── whatsapp_reviews.csv
│
├── RahiPatel_Task_1_Data_Cleaning_&_Preprocessing_–
│   Complete_Solution.ipynb
│
└── README.md
```

**Generated during notebook execution:**

```text
cleaned_reviews_data.csv
```

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Rahi022/Rahi_Patel_Task1-Data-Cleaning-Preprocessing.git

cd Rahi_Patel_Task1-Data-Cleaning-Preprocessing
```

### 2. Install dependencies

```bash
pip install pandas numpy jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Execute the notebook

Open the notebook:

`RahiPatel_Task_1_Data_Cleaning_&_Preprocessing_–_Complete_Solution.ipynb`

Run all cells in sequence. The notebook reads `whatsapp_reviews.csv`, performs the preprocessing operations and exports `cleaned_reviews_data.csv`.

---

## 🔮 Next Steps

The validated output provides a starting point for further review-data analysis, such as rating distribution analysis, review trends and sentiment analysis. These are potential extensions and are not implemented as part of this task.

---

## 👨‍💻 Author

**Rahi Patel**

B.Tech Computer Science & Engineering (AI/ML)  
GSFC University, Vadodara

<a href="https://github.com/Rahi022">
<img src="https://img.shields.io/badge/GitHub-Rahi022-101827?style=for-the-badge&logo=github"/>
</a>

<a href="https://www.linkedin.com/in/rahi-patel-277637318">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

---

<div align="center">

**Task 1 — Data Cleaning & Preprocessing**

*Building reliable datasets through structured data preparation.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101827,45:6D5BD0,100:22D3EE&height=100&section=footer" width="100%"/>

</div>
