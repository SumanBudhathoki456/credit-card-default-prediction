# Credit Card Default Prediction

## Project overview

This project analyzes the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository. It explores how credit limits, demographic categories, repayment status, bill statements, and previous payments are associated with the likelihood of a customer defaulting on the next month's payment.

The notebook includes descriptive statistics, correlation and regression analysis, bootstrap estimation, hypothesis testing, multiple-comparison analysis, classification model comparison, and model evaluation.

## Dataset source

The notebook retrieves the dataset directly from UCI using the `ucimlrepo` package:

```python
from ucimlrepo import fetch_ucirepo

default_of_credit_card_clients = fetch_ucirepo(id=350)
X = default_of_credit_card_clients.data.features
y = default_of_credit_card_clients.data.targets
```

- **Repository:** UCI Machine Learning Repository
- **Dataset:** Default of Credit Card Clients
- **Dataset ID:** 350
- **DOI:** https://doi.org/10.24432/C55S3H

The dataset is fetched at notebook runtime; the raw Excel file is not included in this repository.

## Dataset license

The *Default of Credit Card Clients* dataset is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/legalcode) license. This license permits sharing and adapting the dataset for any purpose, provided appropriate credit is given.

**Dataset attribution:** Yeh, I.-C. (2009). *Default of credit card clients* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

When reusing or adapting the dataset, retain this attribution and identify any changes made. The license statement applies to the dataset; it does not automatically license this project's original notebook, analysis, or other materials.

## Methods and tools

- Python, pandas, NumPy
- Matplotlib and SciPy
- scikit-learn
- Logistic regression, decision tree, random forest, gradient boosting, and neural network classification
- Stratified training, validation, and test splits
- Cross-validation and validation-based model selection
- ROC AUC, log loss, precision, recall, F1-score, and confusion matrix

## How to run

### Google Colab

1. Upload `credit_card_default_prediction.ipynb` to Google Colab.
2. Run the notebook from the first cell. It installs `ucimlrepo` and downloads the dataset from UCI.
3. Run the remaining cells in order.

### Local Jupyter environment

Install the dependencies:

```bash
pip install -r requirements.txt
```

Then open and run `credit_card_default_prediction.ipynb`.

## Important limitations

This is an observational dataset. The results identify associations and predictive patterns, not causal effects. The model should not be used as the sole basis for real credit decisions. Dataset coding conventions and unusual category values are retained and documented in the notebook rather than silently recoded.

## Reference

Yeh, I.-C. (2009). *Default of credit card clients* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

Yeh, I.-C., & Lien, C.-H. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. *Expert Systems with Applications, 36*(2), 2473–2480. https://doi.org/10.1016/j.eswa.2007.12.020
