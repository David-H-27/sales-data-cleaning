# Sales Data Cleaning & Preprocessing

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Project Overview

This project focuses on the preparation, cleaning and validation of a sales dataset containing structural inconsistencies, missing values, redundant variables and numerical inconsistencies.

The main objective was to transform the original dataset into a structured and consistent dataset suitable for further data analysis, visualisation and modelling.

The project follows a step-by-step approach to data quality assessment, problem identification, transformation and validation, followed by the development of a reusable preprocessing pipeline.

## Project Objectives

- Assess the quality and structure of the original dataset.
- Identify and recover incorrectly structured records.
- Handle missing values according to their business context.
- Correct data types and normalise textual information.
- Identify redundant variables and numerical inconsistencies.
- Detect potential outliers using statistical methods.
- Automate preprocessing through a modular pipeline.
- Validate and export the processed dataset.

## Dataset

The dataset was provided as part of an academic training programme and is an adapted version of the publicly available [Sample Sales Data](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data) dataset.

The adapted dataset contains additional variables and data quality issues that were addressed throughout the preprocessing process.

The original dataset contains:

- **2,823 records**
- **32 columns**
- Sales and order information
- Customer and geographical information
- Product and financial information

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and automation |
| Pandas | Data manipulation, cleaning and validation |
| NumPy | Numerical operations and consistency checks |
| CSV module | Recovery of incorrectly structured records |
| Jupyter Notebook | Exploratory analysis and technical documentation |

## Data Cleaning Methodology

### 1. Initial Data Exploration

- Dataset structure and data type assessment.
- Descriptive statistics.
- Missing value analysis.
- Development of a reusable data quality reporting function.

### 2. Recovery of Malformed Records

A total of 1,315 records contained their entire order information within a single column.

Python's built-in `csv` module was used to reconstruct these records while respecting quoted fields, embedded delimiters and original row indices.

All affected records were successfully recovered without removing any observations.

### 3. Missing Value Treatment

Missing values were handled according to the meaning and context of each variable.

Geographical relationships were analysed to address missing territory classifications while preserving existing classifications where insufficient evidence was available to justify changes.

### 4. Data Consistency and Transformation

- Identification and removal of a redundant geographical variable.
- Conversion of numerical and datetime data types.
- Normalisation of whitespace in textual variables.
- Preservation of meaningful identifiers and original text formatting.

### 5. Outlier Detection

Potential outliers were identified using the Interquartile Range (IQR) method.

The analysis identified:

- 81 potential outliers in `SALES`.
- 128 potential outliers in `PROFIT`.

All observations were retained, as statistical outliers do not necessarily represent data quality errors.

### 6. Numerical Consistency Validation

An inconsistency was identified between unit prices, order quantities and sales values.

After validating the relationship between these variables, 1,304 unit prices were recalculated using the following expression:

`PRICEEACH = SALES / QUANTITYORDERED`

The resulting dataset was validated to ensure numerical consistency across all records.

### 7. Automated Preprocessing Pipeline

The preprocessing operations were encapsulated into seven independent functions and combined using the Pandas `.pipe()` method.

The pipeline automates the following transformations:

1. Recovery of malformed records.
2. Missing value treatment.
3. Territory classification.
4. Redundant column removal.
5. Data type conversion.
6. Text normalisation.
7. Unit price recalculation.

The pipeline output was compared with the dataset processed through the step-by-step approach using `pd.testing.assert_frame_equal()`.

The successful validation confirmed that both approaches produced equivalent results for this dataset.

### 8. Data Export and Validation

The processed dataset was exported to CSV and subsequently reimported using explicit data type and missing value configurations.

A final equivalence check confirmed that the processed information was preserved during the export and reimport process.

## Key Results

| Metric | Result |
|---|---:|
| Original records | 2,823 |
| Final records | 2,823 |
| Malformed records recovered | 1,315 |
| Percentage of records recovered | 46.58% |
| Missing values treated after record recovery | 5,157 |
| Unit prices recalculated | 1,304 |
| Original columns | 32 |
| Final columns | 31 |
| Remaining missing values | 0 |
| Fully duplicated records | 0 |
| Numerical consistency | 100% |
| Preprocessing pipeline validation | Passed |
| CSV export validation | Passed |

## Key Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Data quality assessment
- Data recovery and transformation
- Statistical outlier detection
- Numerical consistency validation
- Modular and reusable Python functions
- Automated preprocessing pipelines
- Data export and reproducibility
- Technical documentation

## Installation & Usage

### Requirements

- Python 3.14
- Jupyter Notebook or Visual Studio Code with the Jupyter extension

### Installation

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

Open the notebook, select the appropriate Python environment and execute all cells sequentially.

### Notebook Language

The notebook is currently available in Portuguese. An English version will be added in a future update.

## Conclusion

This project demonstrates a systematic approach to data preparation, combining exploratory analysis, problem-solving, data transformation and validation.

The preprocessing process preserved all original observations while addressing structural and numerical inconsistencies.

The development and validation of an automated pipeline improved the reproducibility and maintainability of the preprocessing workflow, resulting in a structured dataset suitable for subsequent analytical tasks.

## Author

**David Hering Ferreira**

Management Graduate | Junior Data Analyst

[LinkedIn](https://www.linkedin.com/in/david-ferreira-a2aa37380/) | [GitHub](https://github.com/David-H-27)
