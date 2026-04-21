# Employee-Performance-Analysis-Project
Python-based data analysis project focused on employee performance and project cost evaluation using Pandas and NumPy.

##  Overview
This project focuses on analyzing employee performance and project cost efficiency by integrating multiple datasets into a unified, analysis-ready format. The objective is to improve data quality, enable accurate reporting, and support data-driven decision-making.

---

##  Problem Statement
The organization’s data was distributed across multiple sources:
- Employee dataset
- Project dataset
- Seniority dataset

### Challenges:
- Missing values in key fields
- Inconsistent data formats
- Fragmented and unstructured data
- Lack of a single source of truth

---

##  Objectives
- Clean and preprocess raw datasets
- Handle missing and inconsistent data
- Standardize formats across datasets
- Merge datasets into a unified structure
- Apply business logic for performance evaluation
- Generate insights for decision-making

---

##  Tech Stack
- **Python**
- **Pandas**
- **NumPy**
- **Jupyter Notebook**

---

##  Project Workflow

### 1. Data Cleaning
- Identified and handled missing values using running average logic
- Removed duplicates and corrected inconsistencies
- Standardized column names and formats

### 2. Data Transformation
- Split and reformatted columns
- Converted data types for consistency
- Normalized data for easier analysis

### 3. Data Integration
- Merged Employee, Project, and Seniority datasets using common keys
- Created a unified DataFrame for analysis

```python
final_df = (
    emp
    .merge(proj, on='project_id', how='left')
    .merge(sen, on='emp_id', how='left')
)
