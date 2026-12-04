# AI Programming Foundations Project

This project explores Titanic passenger survival using a reproducible Python notebook. It includes data ingestion, reusable cleaning and exploratory functions, three visualizations, and a separate written report. The workflow provides a foundation for future AI projects without training a model.

Dataset: [Titanic – Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data), training data (891 rows, 12 columns), supplied as `titanic.csv` from the Gradio packaged copy.

## Run locally

From the repository folder, using Python 3.13 (tested):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook data_workflow.ipynb
```

On Windows, activate with `.venv\Scripts\activate` instead. In Jupyter, restart the kernel and run all cells. Keep `titanic.csv` beside the notebook. The report is `module_summary.pdf`.

To regenerate dependency versions in a dedicated project environment:

```bash
pip freeze > requirements.txt
```
