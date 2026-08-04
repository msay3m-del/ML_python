Some prompts used for completing the ai portion of the assignment:

## Prompt 1
Given this dataset (iris.csv in the same folder), build a python notebook that loads it, does a stratified train test split with scikit-learn, trains a few classifiers, evaluates them with cross-validation, and picks the best. Also give me a reproducible conda env (environment.yml with python=3.11, numpy, pandas, matplotlib, seaborn, scikit-learn, jupyter) and a short README on how to set it up and run the notebook. Do not look into the manual folder.

## Prompt 2
Add some exploratory data analysis and plots before modeling: check structure and data types, missing values, class balance, summary stats, then visualization with matplotlib/seaborn: overall and by-species boxplots, histograms (overall and colored by class), and a scatterplot/pair matrix. Add a markdown note after each plot saying what you actually see, not just here is a plot.

## Prompt 3
For the models, use the same setup everywhere. Train at least logistic regression, lda, knn, decision tree, gaussian naive bayes, and svm. Compare them with a cv accuracy boxplot (or similar), then justify which one wins before you touch the held-out test set.

## Prompt 4
After you lock in the best model, evaluate it on the test data with accuracy, a confusion matrix, and a classification report. Then write a short conclusion covering key findings, which model won and why, anything surprising from eda, limitations and what youd try next.

## Prompt 5
Print package versions near the top so the run is reproducible, keep random seeds fixed, and make sure the notebook runs top to bottom without any error.
