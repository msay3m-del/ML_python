# Assignment 5a – Machine learning in python

This repository contains the notebook and files for Assignment 5a. The goal of this assignment is to practice the basic machine learning workflow in Python. You will load a dataset, explore it, create visualizations, train multiple machine learning models, compare their performance, and evaluate the best model.

## Source tutorial

Tutorial followed: https://machinelearningmastery.com/machine-learning-in-python-step-by-step/

## Contents
```
ML_python/
|-- manual/
    |-- environment.yml          # Conda environment file
    |-- ML_python.ipynb          # Main notebook
    |-- iris.csv                 # Iris dataset
    └-- README.md                # This file
```
## Getting started

### Clone the repository

```bash
git clone https://github.com/msay3m-del/ML_python.git
cd manual
```

### Create the conda environment

```bash
conda env create -f environment.yml
conda activate assignment5_py
```

### Register python kernel

```bash
python -m ipykernel install --user --name assignment5_py --display-name "Python (assignment5_py)"
```

### Launch jupyter lab

```bash
jupyter lab
```
After running this command, JupyterLab will start. Open the link it gives you in your browser.

## How to use the notebook

1. Open `ML_python.ipynb` in JupyterLab.
2. Run each cell one by one.
3. Review the dataset summaries and visualizations.
4. Compare the machine learning model results.
5. Examine the final model evaluation and predictions.

## Notebook overview

The notebook follows a complete machine learning workflow using the Iris dataset:
- Check Python and package versions
- Load the dataset
- Summarize the dataset
- Explore class distributions
- Create visualizations
  - Box and whisker plots
  - Histograms
  - Scatter plot matrix
- Split the dataset into training and validation sets
- Train several machine learning models
- Compare model performance using cross-validation
- Select the best-performing model
- Evaluate the final model on the validation dataset
- Generate predictions and performance metrics

## Dataset

This assignment uses the Iris flower dataset. The dataset contains measurements of sepal length, width and petal length and width.
The goal is to classify iris flowers into their correct species based on these measurements.

## Software requirements

The Conda environment includes:
- Python 3.10
- numpy
- pandas
- matplotlib
- jupyterlab
- ipykernel
- scipy
- scikit-learn

## License

This repository is intended for educational use only.

## Acknowledgments

For the tutorial:
Jason Brownlee, Machine Learning Mastery
https://machinelearningmastery.com/machine-learning-in-python-step-by-step/
