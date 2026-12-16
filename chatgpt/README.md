# Diabetes classification

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

Install the packages in requirements.txt using Python 3.12. Keep the workbook in the data folder next to this one. Run the following from this folder to execute the notebook and save the output.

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

The notebook labels each set of matching records so all copies stay together. It compares two ways to divide the data. The test sets can share records.

ROC AUC measures how often a positive case scores above a negative one. PR AUC summarises how well the model finds positives without raising too many false alarms. The results are written to results_summary.json and the pictures go in charts.
