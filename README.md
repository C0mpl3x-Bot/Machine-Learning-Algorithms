# Machine Learning

This repository contains supervised and unsupervised machine learning projects completed during my MSc in Artificial Intelligence. I used PyTorch for the regression, logistic classification and neural network labs, and NumPy and SciPy for the Gaussian mixture lab. I compared how changes to the models and hyperparameters affected the results.

## Projects

Start with the notebook for each lab. It contains the coursework instructions, marked questions, implementation and saved outputs. The accompanying PDF gives my written answers to the marked questions.

Labs 3, 4 and 6 are grouped in [Linear Regression, Logistic Regression and Multilayer Perceptrons](linear-logistic-regression-and-mlps/README.md).

Click a lab name for its overview, implementation details, and instructions for running the notebook.

| Lab | Notebook | Written answers |
| --- | --- | --- |
| [3 · Linear regression](linear-logistic-regression-and-mlps/linear-regression/README.md) | [Open notebook](linear-logistic-regression-and-mlps/linear-regression/lab_03_linear_regression.ipynb) | [Answers to lab questions](linear-logistic-regression-and-mlps/linear-regression/linear-regression-report.pdf) |
| [4 · Logistic classification](linear-logistic-regression-and-mlps/logistic-classification/README.md) | [Open notebook](linear-logistic-regression-and-mlps/logistic-classification/lab_04_logistic_classification.ipynb) | [Answers to lab questions](linear-logistic-regression-and-mlps/logistic-classification/logistic-classification-report.pdf) |
| [6 · Feedforward neural networks](linear-logistic-regression-and-mlps/feedforward-neural-networks/README.md) | [Open notebook](linear-logistic-regression-and-mlps/feedforward-neural-networks/lab_06_feedforward_neural_networks.ipynb) | [Answers to lab questions](linear-logistic-regression-and-mlps/feedforward-neural-networks/feedforward-neural-networks-report.pdf) |
| [8 · Gaussian mixtures for vowel classification](gaussian-mixture-models-for-vowel-classification/README.md) | [Open notebook](gaussian-mixture-models-for-vowel-classification/lab_08_gaussian_mixture_models_for_vowel_classification.ipynb) | [Answers to lab questions](gaussian-mixture-models-for-vowel-classification/gaussian-mixture-models-for-vowel-classification-report.pdf) |

## Setup

Install the Python dependencies in a virtual environment from the repository root:

```bash
pip install -r requirements.txt
```

## Folder structure

~~~text
Machine-Learning-Algorithms/
├── README.md
├── .gitignore
├── gaussian-mixture-models-for-vowel-classification/
│   ├── README.md
│   ├── gaussian-mixture-models-for-vowel-classification-report.pdf
│   ├── lab_08_gaussian_mixture_models_for_vowel_classification.ipynb
│   ├── PB_data.npy
│   └── data/
│       ├── GMM_params_phoneme_01_k_03.npy
│       ├── GMM_params_phoneme_01_k_06.npy
│       ├── GMM_params_phoneme_02_k_03.npy
│       └── GMM_params_phoneme_02_k_06.npy
├── linear-logistic-regression-and-mlps/
│   ├── README.md
│   ├── feedforward-neural-networks/
│   │   ├── README.md
│   │   ├── feedforward-neural-networks-report.pdf
│   │   └── lab_06_feedforward_neural_networks.ipynb
│   ├── linear-regression/
│   │   ├── README.md
│   │   ├── lab_03_linear_regression.ipynb
│   │   └── linear-regression-report.pdf
│   └── logistic-classification/
│       ├── README.md
│       ├── lab_04_logistic_classification.ipynb
│       └── logistic-classification-report.pdf
└── requirements.txt
~~~
