# Customer Churn Prediction

## Project question

Can customer account and service details help us identify customers who may leave a telecom service?

This beginner friendly project studies the IBM Telco Customer Churn sample. It cleans the data, explores churn, compares logistic regression and a decision tree, and explains the results in a Jupyter notebook.

## Data sources and how they connect

1. **IBM Telco Customer Churn sample** — one row per fictional customer. The notebook downloads the public CSV from IBM's repository.
2. **FCC 2024 Communications Marketplace Report (2022 figures)** — an independent table of U.S. household availability, residential connections, and adoption rates by fixed broadband technology.

The notebook joins on the technology category: `DSL` maps to FCC copper and `Fiber optic` maps to FCC FTTP. The customer category `No` has no FCC technology match. This many-to-one join is valid at the technology level, but FCC values are national aggregates from 2022 and are not measurements for each fictional customer. The FCC figures are used as context only, not as individual churn predictors. See `references.md` for details and limits.

## Project files

- `notebooks/customer_churn_analysis.ipynb` — the analysis and explanations.
- `data/fcc_service_crosswalk.csv` — FCC technology-level measurements and the category crosswalk used for the join.
- `references.md` — source links, citation notes, and limitations.
- `requirements.txt` — Python packages.

The IBM sample is downloaded when the notebook runs, so it is not duplicated in this project folder.

## Run the notebook

1. Install Python 3.10 or newer.
2. In a terminal, install the packages with `pip install -r requirements.txt`.
3. Start Jupyter with `jupyter notebook`.
4. Open `notebooks/customer_churn_analysis.ipynb` and run cells from top to bottom.

Run the `jupyter notebook` command from the `customer-churn-project` folder so the notebook can find `data/fcc_service_crosswalk.csv`. The notebook also needs internet access for the IBM CSV download.

## Methods in plain language

We first check rows, columns, missing values, and the churn balance. We then compare churn across a few customer groups. The notebook uses Pandas `get_dummies` to turn text categories into 0/1 columns, then fits logistic regression and a small decision tree with direct Scikit-learn calls. Both models use a held out test set, and we report accuracy, precision, recall, and F1 score. A fixed random seed makes the split repeatable.

## Results from the saved run

The table shows the scores on the same stratified test set of 1,761 customers.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.807 | 0.664 | 0.555 | 0.604 |
| Decision tree | 0.785 | 0.600 | 0.570 | 0.585 |

Logistic regression had higher accuracy, precision, and F1. The decision tree found a slightly larger share of churners, as shown by its higher recall. These scores come from one split of a fictional sample and do not guarantee performance on real customers. See the notebook for the full results and interpretation.

## Important limits

The IBM data is a fictional sample, not a current telecom customer list. A good test score on this sample does not guarantee similar results in a real company. The FCC crosswalk is descriptive context only; it is not used as a model feature. The analysis shows association and predictive performance, not proof that a service or contract causes churn.

