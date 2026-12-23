# Hospital Readmission Prediction

## Project Overview

This project investigates hospital readmission among diabetic patients using the UCI Diabetes 130-US Hospitals dataset, covering patient encounters from 1999 to 2008.

The project focuses on two machine learning tasks:

1. **Regression:** Predicting length of hospital stay using `time_in_hospital`.
2. **Classification:** Predicting readmission within 30 days using the `readmitted` outcome.

The project also investigates model reliability, a limited follow-up capacity of 15%, and model performance across demographic groups.

## Objectives

- Audit and prepare the dataset.
- Perform exploratory data analysis.
- Build and evaluate length-of-stay regression models.
- Build and evaluate 30-day readmission classifiers.
- Compare models using appropriate validation methods.
- Investigate a follow-up strategy under a 15% outreach constraint.
- Examine fairness and performance across age and gender, including comparisons with and without race.
- Develop an interactive Streamlit decision-support application.
- Document methods, results, limitations, and recommendations.

## Repository Structure

- `data/` — data files and processed datasets
- `notebooks/` — analysis and modelling notebooks
- `src/` — reusable Python code
- `models/` — saved model pipelines
- `app/` — Streamlit application
- `reports/` — report and presentation
- `figures/` — exported visualizations

## Dataset

The project uses the UCI Diabetes 130-US Hospitals dataset.

The expected source files are:

- `diabetic_data.csv`
- `IDS_mapping.csv`

Dataset documentation, licensing, and data-handling details will be verified before final publication.

## Methods

The project will use reproducible preprocessing pipelines, baseline comparisons, cross-validation, model selection, and held-out test evaluation.

## Results

Model results and conclusions will be added after the experiments have been completed and validated.

## Limitations and Ethical Considerations

The project will document dataset limitations, prediction-time constraints, potential bias, and the risks of using model predictions to support healthcare decisions.

## How to Run

Setup instructions and application launch commands will be added after the environment and application are finalized.
