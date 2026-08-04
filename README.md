# Assignment 5a — Machine Learning in Python

End-to-end Iris flower classification in Python. This repository contains two parallel implementations of the same workflow:

| Path | Approach | Notebook |
|------|----------|----------|
| [`manual/`](manual/) | Hands-on tutorial walkthrough | `ML_python.ipynb` |
| [`ai/`](ai/) | AI-assisted implementation | `notebook.ipynb` |

Both versions load the classic Iris dataset, explore and visualize it, train several classifiers with cross-validation, select a best model, and evaluate it on held-out data.

**Source tutorial (manual path):** [Machine Learning in Python Step-By-Step](https://machinelearningmastery.com/machine-learning-in-python-step-by-step/) (Jason Brownlee, Machine Learning Mastery)

---

## Repository layout

```
ML_python/
├── README.md                 # This file
├── .gitignore
├── manual/                   # Tutorial-based implementation
│   ├── ML_python.ipynb
│   ├── environment.yml       # conda env: assignment5_py
│   ├── iris.csv              # local dataset (see Dataset)
│   └── README.md
└── ai/                       # AI-assisted implementation
    ├── notebook.ipynb
    ├── environment.yml       # conda env: iris-ml-ai
    ├── iris.csv
    ├── README_AI.md
    └── PROMPTS.md            # prompts used to generate the AI version
```

The two directories are independent. Use either path on its own; do not mix their environments or assume shared paths.

---

## Dataset

Both notebooks use a local copy of the **Iris** flower dataset (`iris.csv`):

| Property | Detail |
|----------|--------|
| Samples | 150 (50 per species) |
| Features | sepal length, sepal width, petal length, petal width (cm) |
| Target | species label (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`) |
| Header | none — column names are assigned in the notebook |
| Missing values | none |

Place `iris.csv` in the same folder as the notebook you are running (`manual/` or `ai/`). Note that `*.csv` is listed in `.gitignore`, so a fresh clone may not include the file; copy it into the working directory before running.

---

## Quick start

### Clone

```bash
git clone https://github.com/msay3m-del/ML_python.git
cd ML_python
```

### Option A — Manual tutorial version

```bash
cd manual
conda env create -f environment.yml
conda activate assignment5_py
python -m ipykernel install --user --name assignment5_py --display-name "Python (assignment5_py)"
jupyter lab
```

Open `ML_python.ipynb` and run cells top to bottom.

**Environment (`assignment5_py`):** Python 3.10, numpy, pandas, matplotlib, scipy, scikit-learn, jupyterlab, ipykernel

### Option B — AI-assisted version

```bash
cd ai
conda env create -f environment.yml
conda activate iris-ml-ai
jupyter lab notebook.ipynb
```

Run **Kernel → Restart & Run All**. The notebook expects `iris.csv` beside it.

**Environment (`iris-ml-ai`):** Python 3.11, numpy, pandas, matplotlib, seaborn, scikit-learn, jupyter

For more detail on the AI path, see [`ai/README_AI.md`](ai/README_AI.md). Prompts used to generate that work are in [`ai/PROMPTS.md`](ai/PROMPTS.md).

---

## What each notebook does

Shared workflow in both versions:

1. Verify / import libraries (and record versions where applicable)
2. Load `iris.csv` and inspect the data
3. Summarize dimensions, types, distributions, and class balance
4. Visualize features (boxplots, histograms, scatter / pair matrix)
5. Stratified train–validation (or train–test) split
6. Train multiple classifiers and compare them with *k*-fold cross-validation
7. Select the best model by CV performance
8. Evaluate on the held-out set (accuracy, confusion matrix, and related metrics)

### Models compared

| Model | `manual/` | `ai/` |
|-------|:---------:|:-----:|
| Logistic Regression | ✓ | ✓ |
| Linear Discriminant Analysis (LDA) | ✓ | ✓ |
| *k*-Nearest Neighbors (KNN) | ✓ | ✓ |
| Decision Tree / CART | ✓ | ✓ |
| Gaussian Naive Bayes | | ✓ |
| Support Vector Machine (SVM) | ✓ | ✓ |

The AI notebook also adds interpretive markdown after EDA and plots, stratified CV comparison charts, a classification report, and a written conclusion (findings, limitations, next steps).

---

## Manual vs AI at a glance

| | Manual | AI-assisted |
|-|--------|-------------|
| Goal | Follow the published Python ML tutorial | Independent, AI-generated pipeline |
| Notebook | `manual/ML_python.ipynb` | `ai/notebook.ipynb` |
| Conda env name | `assignment5_py` | `iris-ml-ai` |
| Python | 3.10 | 3.11 |
| Extra viz / docs | Tutorial-style cells | Seaborn pair plots, markdown interpretations, `PROMPTS.md` |
| Docs | [`manual/README.md`](manual/README.md) | [`ai/README_AI.md`](ai/README_AI.md) |

---

## Requirements

- [Conda](https://docs.conda.io/) (or Mamba) to create environments from `environment.yml`
- JupyterLab or Jupyter Notebook
- Local `iris.csv` next to the notebook you run

No remote data download is required once the CSV is present.

---

## License and acknowledgments

Educational use only.

Manual path follows Jason Brownlee’s Machine Learning Mastery tutorial:

https://machinelearningmastery.com/machine-learning-in-python-step-by-step/

The `ai/` directory was produced with AI assistance and is documented separately from the manual tutorial materials.
