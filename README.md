# Credit Default Prediction Using Machine Learning

ESILV – Machine Learning project (Financial Engineering major).

**Team:** Roman Cianci, Romain Duale, Joséphine Sauvé, Alban Murat

## Research question

> To what extent can Machine Learning models improve the prediction of credit card payment default compared with a traditional logistic regression model?

## Dataset

[Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) – UCI Machine Learning Repository: 30,000 clients from Taiwan (2005), 23 explanatory variables, binary target (default payment next month).

## Installation

```bash
pip install -r requirements.txt
jupyter notebook PROJET_ML.ipynb
```

The notebook downloads the dataset from UCI with `ucimlrepo`, so an internet connection is needed. A copy of the original Excel file is also in [data/](data/).

## Repository structure

| File | Content |
|---|---|
| `PROJET_ML.ipynb` | Code and results (data preparation, baseline, experiments, final evaluation) |
| `Project Specification - Predicting Credit Default with ML.pdf` | Week 1 project specification |
| `data/` | Original dataset (Excel) |
| `requirements.txt` | Python dependencies |

## License

See [LICENSE](LICENSE).

