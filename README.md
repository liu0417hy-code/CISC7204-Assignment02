
# CISC7204 – Assignment 02

## College Tuition and Graduate Earnings

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Course](https://img.shields.io/badge/Course-CISC7204-green)

## 1. Project Overview

This repository presents Assignment 02 for CISC7204
Data Science and Data Visualization at the
University of Macau.

The project investigates the relationship between
annual undergraduate tuition and median earnings
among U.S. four-year colleges, with a particular
focus on differences between public and private
institutions.

This assignment represents the project proposal
and preliminary implementation stage rather than
the final semester project.

## 2. Research Question

Is annual undergraduate tuition associated with
the median earnings of students who are working
and not enrolled 10 years after entering U.S.
four-year colleges, and does this relationship
differ between public and private institutions?

## 3. Data Source

The dataset is obtained from the U.S. Department
of Education's College Scorecard.

- Website: https://collegescorecard.ed.gov/data/
- Source file: Most-Recent-Cohorts-Institution.csv
- Unit of analysis: Individual colleges
- Sample: Predominantly bachelor's-degree institutions

### Key Variables

| Variable | Description |
|---|---|
| unit_id | Institution identifier |
| institution_name | College name |
| tuition_in | Annual in-state tuition |
| tuition_out | Annual out-of-state tuition |
| earnings_10yr | Median earnings 10 years after entry |
| earnings_count | Earnings observation count |
| institution_type | Public or private institution |

## 4. Methodology

The preliminary analysis follows these steps:

1. Data collection and variable selection
2. Identification of four-year colleges
3. Treatment of missing and suppressed values
4. Removal of invalid observations
5. Classification of public and private colleges
6. Calculation of descriptive statistics
7. Exploratory data analysis
8. Data visualization

Public in-state tuition is used as the main
public-college benchmark. Public out-of-state
tuition is included only in the initial tuition
distribution comparison.

## 5. Data Visualization

The Jupyter Notebook includes:

- Box plots of tuition distributions
- Regression scatter plots of tuition and earnings
- Radar charts comparing summary statistics
- Violin plots comparing earnings distributions

These visualizations demonstrate the planned
analytical workflow and chart selection.

The notebook is a preliminary implementation
sample and does not present final research
conclusions.

## 6. Repository Structure

- README.md: Project documentation
- requirements.txt: Required Python libraries
- CISC7204-Assgn02-Pair14-CollegeTuition-Earnings-Analysis.ipynb:
  Python implementation and visualizations
- CISC7204-Assgn02-Pair14-RevisedProjectProposal.docx:
  Revised project proposal
- cleaned_data.csv: Cleaned analysis dataset
- college.csv: Identical copy of the cleaned dataset

## 7. How to Run

1. Download or clone this repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Obtain Most-Recent-Cohorts-Institution.csv
   from the College Scorecard data source.
4. Place the source CSV in the same directory
   as the Jupyter Notebook.
5. Open the notebook using Jupyter Notebook.
6. Select Run All to execute the analysis.

The original source CSV is not currently included
in this repository. The cleaned dataset is
provided for inspection and further analysis.

For exact reproduction, use the original dataset
version used in the assignment.

## 8. Team Members and Contributions

### Liu Haiyue

- CSV dataset selection
- Research topic and research question
- Project purpose
- Criteria for success
- Project coordination and final review

### Li Wai Cheng

- Project tasks
- Jupyter Notebook implementation
- Project checklist
- Final integration

Both members contributed to progress monitoring,
communication, coordination, and final review.

## 9. Learning Outcomes

Through this assignment, we developed practical
skills in data preparation, exploratory data
analysis, descriptive statistics, data
visualization, and collaborative project design.

We also learned the importance of data quality,
consistent comparison groups, reproducibility,
and distinguishing statistical association
from causation.

## 10. Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## 11. Course Information

- University: University of Macau
- Course: CISC7204 – Data Science and Data Visualization
- Assignment: Assignment 02
- Pair: 14
- Year: 2026

## Personal Data Science Portfolio

https://liu0417hy-code.github.io/
