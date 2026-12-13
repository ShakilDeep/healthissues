# Age-Related Condition Detection

Classifies whether a person has an age-related medical condition from anonymised measurements.

## How it works

- Data: `Data/train.csv` (617 records)
- Missing values are imputed and categorical values label-encoded
- Model: random forest with 100 trees

## Result

94% accuracy on a held-out 20% validation split. Accuracy alone can flatter a model when classes are uneven.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "try.ipynb"
```
