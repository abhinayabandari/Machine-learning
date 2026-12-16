# Diabetes workbook lab

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

Use Python 3.12 with the packages listed in requirements.txt. The original spreadsheet belongs in the neighbouring data folder. Open a terminal here and use this command to run all cells.

```sh
PYTHONDONTWRITEBYTECODE=1 PYTHONWARNINGS=ignore python3 <<'PYTHON'
from pathlib import Path
import nbformat
from nbconvert.preprocessors import ExecutePreprocessor

file = Path("diabetes_lab.ipynb")
book = nbformat.read(file, as_version=4)
ExecutePreprocessor(timeout=900, kernel_name="python3").preprocess(
    book, {"metadata": {"path": "."}}
)
nbformat.write(book, file)
PYTHON
```

Every copy of the same record travels with the others when the rows are split. Some records appear in both test sets. A piece of each training set is kept aside for the curves and for selecting which mistakes to show.

Use the charts folder for the pictures and results_summary.json for the saved numbers. ROC AUC checks the ranking of positives against negatives. PR AUC describes the balance between finding positive cases and making correct positive calls.
