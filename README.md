# WTA Player Success: Data Analysis and Machine Learning

This project investigates which player characteristics and performance measures are associated with success in women's professional tennis. It combines exploratory data analysis with regression and classification models to understand and predict player outcomes.

## Project objectives

The analysis focuses on five research questions:

1. Which player profile characteristics are most strongly associated with a higher win percentage?
2. Which performance characteristics are most strongly associated with a higher win percentage?
3. Which model most accurately predicts a player's win percentage?
4. Which model most accurately predicts a player's rank class?
5. Which model most accurately predicts a player's age class?

## Data

The project combines information from multiple tennis data sources to create a WTA player and match-performance database containing:

- 1,692 player career profiles
- Ten years of performance statistics, covering 2014–2023
- 49,320 match records

The datasets include player profile variables such as age, height, ranking, and career experience, together with match and performance information including tournament, location, playing surface, round, and other match-specific attributes.

### Data sources

- [Tennis Abstract data](http://tennis-data.co.uk/alldata.php)
- [WTA player profiles](https://www.wtatennis.com/players/)
- [WTA statistics](https://www.wtatennis.com/stats)
- [WTA singles rankings](https://www.wtatennis.com/rankings/singles)
- [Jeff Sackmann's WTA tennis data](https://github.com/JeffSackmann/tennis_wta)

## Methods

The project evaluates several machine-learning approaches for both prediction and classification.

### Regression

Regression models are used to predict player win percentage. The analysis includes:

- Single-variable linear regression
- Multiple linear regression
- k-nearest-neighbours regression
- Train–test splitting
- k-fold cross-validation
- Feature standardisation and normalisation
- Selection of an appropriate value of *k*

Regression performance is assessed using measures including R², root mean square error (RMSE), and composite evaluation scores.

### Classification

Classification models are used to predict:

- Player rank class
- Player age class

Three classification models are evaluated for each classification task. Accuracy is used to compare model performance.

## Key findings

The analysis found that:

- Rank and career match experience were the strongest individual player-profile characteristics associated with win percentage among the tested profile variables.
- The most suitable predictive model depends on the target variable and the selected feature set.
- Both profile characteristics and performance statistics can be used to build models for estimating win percentage and classifying players by rank and age.

For the complete analysis, including data preparation, visualisations, model comparisons, evaluation metrics, and conclusions, see the project report.

## Repository contents

| File | Description |
| --- | --- |
| [`A2_ProjectReport.html`](A2_ProjectReport.html) | Formatted project report containing the research questions, analysis, results, and conclusions. |
| [`A2_JupyterNotebook.html`](A2_JupyterNotebook.html) | Exported Jupyter Notebook containing the analysis workflow and model implementation. |

## How to view the project

The files are exported HTML documents and can be viewed directly in a web browser:

1. Open [`A2_ProjectReport.html`](A2_ProjectReport.html) to read the report.
2. Open [`A2_JupyterNotebook.html`](A2_JupyterNotebook.html) to review the notebook cells, code, outputs, and visualisations.

Because the repository currently contains HTML exports rather than the original notebook and raw datasets, reproducing the analysis requires obtaining the source data and original analysis environment separately.

## Author

**Esdras Luna**  
Student ID: **23015971**

## Academic context

This repository contains the Assignment 2 project for data analysis and machine learning.
