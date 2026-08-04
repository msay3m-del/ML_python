# Iris Flower Classification — AI-Assisted Version

## Project Overview

This project is an end-to-end machine learning classification pipeline for the classic Iris flower dataset. It loads local data, performs exploratory data analysis and visualization, trains multiple classifiers, compares them with cross-validation, selects the best model, and evaluates final predictions on a held-out test set.

**This is the AI-assisted version of the assignment.** The notebook, environment specification, and supporting documentation were generated with AI assistance and then verified for sequential executability.

## Dataset Description

The dataset file `iris.csv` is included in this directory and contains measurements for three Iris species:

| Column           | Description                          |
|------------------|--------------------------------------|
| sepal_length     | Sepal length in centimeters          |
| sepal_width      | Sepal width in centimeters           |
| petal_length     | Petal length in centimeters          |
| petal_width      | Petal width in centimeters           |
| class            | Species label (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`) |

There are 150 samples (50 per class) and four numeric features. The CSV has no header row; column names are assigned when loading.

## Environment Setup

Create and activate the conda environment from `environment.yml`:

```bash
cd ai
conda env create -f environment.yml
conda activate iris-ml-ai
```

If the environment already exists and you need to update it:

```bash
conda env update -f environment.yml --prune
conda activate iris-ml-ai
```

## How to Run the Notebook

1. Activate the environment (`conda activate iris-ml-ai`).
2. From the `ai/` directory, launch Jupyter:

```bash
jupyter notebook notebook.ipynb
```

   Or use JupyterLab:

```bash
jupyter lab notebook.ipynb
```

3. Run all cells from top to bottom (**Cell → Run All** / **Kernel → Restart & Run All**).

The notebook expects `iris.csv` in the same directory as `notebook.ipynb`. No path edits should be required.

## Models Evaluated

The following scikit-learn classifiers are trained and compared with stratified *k*-fold cross-validation:

- Logistic Regression
- Linear Discriminant Analysis (LDA)
- *K*-Nearest Neighbors (KNN)
- Decision Tree
- Gaussian Naive Bayes
- Support Vector Machine (SVM)

The best model (by mean cross-validation accuracy) is refit on the training set and evaluated on the held-out test set using accuracy, a confusion matrix, and a classification report.

## Summary of Findings

- Exploratory analysis shows clear class structure: *Iris-setosa* is linearly separable from the other two species, especially on petal measurements.
- Petal length and petal width are the most discriminative features; sepal features show more overlap between *versicolor* and *virginica*.
- Cross-validation typically ranks linear and margin-based models (e.g., LDA, Logistic Regression, SVM) highly on this compact, well-behaved dataset.
- Final test-set accuracy is expected to be high (often ≥ 0.95), consistent with Iris being a classic benchmark with strong feature–label relationships.
- Limitations include the small sample size, balanced classes (not representative of all real problems), and lack of hyperparameter tuning beyond defaults / light settings.

See the **Conclusion** section of `notebook.ipynb` for the full discussion tied to the actual run outputs.

## Files in This Directory

| File              | Purpose                                      |
|-------------------|----------------------------------------------|
| `iris.csv`        | Local Iris dataset                           |
| `notebook.ipynb`  | Full analysis and modeling notebook          |
| `environment.yml` | Conda environment specification              |
| `README_AI.md`    | This README                                  |
| `PROMPTS.md`      | Prompts used to generate this AI-assisted work |
