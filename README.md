# PRCP-1000 Portuguese Bank Marketing

## Project purpose

This project analyzes Portuguese bank marketing campaign data, builds models to predict whether a client subscribes to a term deposit, compares model performance, and provides recommendations for the bank’s marketing team.

## Dataset

The analysis uses all 41,188 records and 21 columns from "bank-additional-full.csv". The CSV uses a semicolon (";") delimiter. The target column is "y": "yes" means the client subscribed and "no" means they did not.

Place the file here:

```text
data/raw/bank-additional-full.csv
```

The dataset covers direct marketing campaigns from May 2008 to November 2010. The project uses this full dataset only; it does not combine it with the other CSV versions in the assignment package.

**Source:** [PRCP-1000 Portuguese Bank Marketing dataset archive](https://d3ilbtxji3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1000-PortugeseBank.zip)

## Project contents

- "notebooks/PRCP-1000-Portuguese-Bank-Marketing.ipynb" — data analysis, statistical analysis, feature preparation, model training and evaluation, and marketing recommendations
- "data/raw/bank-additional-full.csv" — source data
- "requirements.txt" — Python package requirements

## Setup and running the notebook

Open PowerShell in the project folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --no-cache-dir -r requirements.txt
```

In VS Code, open the notebook, select the ".venv" Python environment as its kernel, and choose **Run All**.

## Modeling note

The "duration" column is excluded from the realistic pre-call prediction models because call duration is only known after the call has ended. The models are compared using precision, recall, F1, ROC-AUC, and confusion matrices.