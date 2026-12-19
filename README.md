# What Gives a UFC Fighter the Edge?

DS3000 final project by Kyle Johnson, Kevin Le, and Charles (Chris) Mazzeo.

## Summary

Commentators often claim that physical traits like reach, height, and stance give MMA fighters an advantage. We tested two questions with data on 167 professional fighters collected from the API-Sports MMA API: (1) do physical traits give a fighter an edge, measured by career win percentage, and (2) does a fighter's body shape how they win, by knockout (KO), submission, or decision? Model 1 is a multiple linear regression coded by hand with NumPy (the normal equation) that predicts win percentage. Model 2 is a scikit-learn random forest classifier that predicts a fighter's main win style. Neither model predicted meaningfully better than a simple baseline, which suggests body measurements alone say little about how often or how a fighter wins.

## How to run

All data files are included, so no API key is needed. Put every file from this repo in one folder and run the notebooks top to bottom in this order:

1. **`Phase_II_Final.ipynb`** builds the data set. It reads `fighters_raw.json` and the three `records_batch*.json` files, cleans and merges them, and saves `ufc_fighters_clean.csv` (167 fighters). It only contacts the API if those JSON files are missing. Since `ufc_fighters_clean.csv` is already in the repo, this step is optional.
2. **`Model1_Linear_Regression.ipynb`** fits Model 1 (Question 1) and saves `model1_results.png` and `model1_assumptions.png`.
3. **`Model2_Random_Forest.ipynb`** fits Model 2 (Question 2) and saves its figures to a `figures/` folder.

## Files

| File | What it is |
| --- | --- |
| `Phase_II_Final.ipynb` | Data pipeline, Phase II visualizations, model-checking functions, and ethics discussion |
| `Model1_Linear_Regression.ipynb` | Model 1: hand-coded multiple linear regression |
| `Model2_Random_Forest.ipynb` | Model 2: random forest classifier |
| `ufc_fighters_clean.csv` | Final data set, one row per fighter (167 rows) |
| `fighters_raw.json` | Raw fighter profiles from the API |
| `records_batch1.json`, `records_batch2.json`, `records_batch3.json` | Raw fighter records from the API, one batch per group member |
| `Phase 2 Data Pipeline.ipynb`, `Part3Visualizations.ipynb`, `Part4_Model_Checks_Kevin.ipynb` | Earlier Phase II working notebooks, already combined into `Phase_II_Final.ipynb`. They don't need to be run, and `Phase 2 Data Pipeline.ipynb` asks for an API key as soon as it starts. |

## Packages

Python 3 with pandas, numpy, matplotlib, scikit-learn, scipy, and requests:

```
pip install pandas numpy matplotlib scikit-learn scipy requests
```

Random forest results can differ slightly between scikit-learn versions. The numbers in our report come from the saved outputs in `Model2_Random_Forest.ipynb`.
