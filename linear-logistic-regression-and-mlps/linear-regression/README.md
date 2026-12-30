# Linear Regression

- [Start with the lab notebook](lab_03_linear_regression.ipynb)
- [Written answers to the notebook questions](linear-regression-report.pdf)

Follow the regression notebook for the diabetes data, gradient updates and experiments. The PDF gives my answers about the fitted coefficients, learning rate and regularisation.

## Overview

In this notebook I built a linear regression model in PyTorch to predict diabetes progression. I looked at how individual features affect the predictions and how the learning rate affects the training and test errors. A separate exercise uses a small set of points to investigate polynomial regression and regularisation.

## Implementation

- Implemented a linear regression layer, mean squared error and a gradient descent update.
- Compared training and test errors across several learning rates on the diabetes data.
- Fitted a fifth-degree polynomial in the separate exercise and tested the effect of an L2 penalty on its coefficients.

## Running the lab

Install the dependencies from the [module requirements](../../requirements.txt) and run the notebook from this folder. The notebook downloads the [diabetes table from North Carolina State University](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.tab.txt) when the data-loading cell runs.

## Folder structure

~~~text
linear-regression/
├── README.md
├── lab_03_linear_regression.ipynb
└── linear-regression-report.pdf
~~~
