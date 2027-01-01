# Titanic Data Cleaning

## Problem statement
The raw Titanic data has missing values and unclear column names, so it is not ready for analysis.

## Dataset details
Titanic, 891 passengers, 12 columns. Source: https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

## Approach
- Filled 177 missing ages with the median for the same class and sex
- Filled 2 missing ports with the most common one
- Replaced Cabin (687 missing) with a has_cabin flag
- Checked duplicates (none found), converted types, renamed columns

## Results
- Clean dataset with 891 rows and no missing values (titanic_clean.csv)
- Survival: women 74%, men 19%
- Survival: 1st class 63%, 2nd 47%, 3rd 24%
- Overall survival: 38%

## How to run
```
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
