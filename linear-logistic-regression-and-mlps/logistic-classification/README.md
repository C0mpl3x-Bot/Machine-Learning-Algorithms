# Logistic Classification

- [Start with the lab notebook](lab_04_logistic_classification.ipynb)
- [Written answers to the notebook questions](logistic-classification-report.pdf)

Follow the Iris notebook for the class comparisons and decision boundaries. The PDF answers the questions on normalisation, classification and test accuracy.

## Overview

In this notebook I used the Iris dataset to explore binary and multiclass classification with logistic regression. I started by separating Setosa from the other classes, then trained a classifier for each of the three Iris species.

## Implementation

- Standardised the features and implemented binary cross-entropy and gradient descent for the binary classifier.
- Plotted the learned decision boundary and compared how the Iris classes were separated.
- Used three one-vs-rest classifiers and combined their outputs to predict a species.

## Results

The multiclass example achieved 90% test accuracy in the saved notebook output.

## Running the lab

Install the dependencies from the [module requirements](../../requirements.txt) and run the notebook from this folder.

## Folder structure

~~~text
logistic-classification/
├── README.md
├── lab_04_logistic_classification.ipynb
└── logistic-classification-report.pdf
~~~
