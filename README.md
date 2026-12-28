# Iris Flower Classification

A beginner machine-learning project that classifies Iris flowers into three species using the built-in Iris dataset from scikit-learn.

## Notebook UI / analysis preview

![Iris notebook analysis UI preview](assets/iris-notebook-ui-preview.svg)

*Conceptual notebook-style presentation of the dataset and evaluation workflow. It is not a screenshot of a live notebook or a claim about a specific model score.*

## Visual workflow

![Iris Flower Classification workflow](assets/iris-classification-workflow.svg)

*Workflow diagram of the notebook's dataset, training, prediction, and evaluation steps.*

## Model and workflow

The Jupyter notebook follows this workflow:

1. Load the Iris dataset with `sklearn.datasets.load_iris`.
2. Explore the data using pandas and descriptive statistics.
3. Visualize feature relationships with Seaborn.
4. Split the dataset into training and test sets using a stratified 80/20 split.
5. Train a `RandomForestClassifier` with 100 trees.
6. Evaluate predictions using accuracy, a classification report, and a confusion matrix.
7. Inspect feature importance and try predictions for new flower measurements.

## Technology

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## Run in Google Colab or locally

Open `Iris_Flower_Classification.ipynb` in Google Colab or Jupyter Notebook.

Install dependencies locally:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

## Dataset

The notebook loads the classic Iris dataset directly from scikit-learn; a separate CSV download is not required. It contains four numeric flower measurements and three target species.

## Evaluation note

The notebook reports performance on a held-out test split. Results on this small, well-known educational dataset should not be interpreted as evidence of production-level generalization.

## Project status

Educational machine-learning classification exercise. The notebook includes model training, evaluation, visualization, and a simple interactive prediction cell.
