# Gaussian Mixture Models for Vowel Classification

- [Start with the lab notebook](lab_08_gaussian_mixture_models_for_vowel_classification.ipynb)
- [Written answers to the notebook questions](gaussian-mixture-models-for-vowel-classification-report.pdf)

Start with the notebook for the formant plots, expectation-maximisation algorithm and classification exercises. The PDF answers the marked questions and discusses the singular covariance example.

## Overview

The aim of this project was to investigate how a mixture of Gaussians can model a set of vowel formant features. I used the Peterson–Barney dataset and experimented with different numbers of Gaussian components to identify how they affect the model and the classification results.

## Implementation

- Visualised formant features to identify clusters in the dataset.
- Used the expectation-maximisation algorithm to fit Gaussian mixture models.
- Compared repeated training runs and the effect of the number of mixture components.
- Used the fitted models to classify samples and calculated the accuracy and misclassification error.

## Results

| Number of components | Accuracy reported | Misclassification error |
| --- | ---: | ---: |
| K = 3 | 95.07% | 4.93% |
| K = 6 | 96.05% | 3.95% |

The notebook scores the classifiers on the same observations of phonemes 1 and 2 used to fit the mixtures. On those observations, six components improved accuracy by less than one percentage point.

## Running the Notebook

Use Google Colab for the notebook as written. When the upload cell opens, select `PB_data.npy` from this project folder. Colab places it in the notebook working directory.

The fitting cells write parameters into `data/`. To use the [four saved parameter files](data/), create a `data/` folder in the Colab working directory and upload the files there. Run the setup cells, including the definition of `get_predictions` and the cell that builds `X_full` from F1 and F2. Then run questions 5 and 6 to score the supplied models. Run the fitting cells separately if you want to regenerate the parameters.

The table above uses the notebook’s saved classification outputs. In question 8, adding F1 + F2 as a third feature produces a singular covariance matrix. The saved run shows a NaN error in that exercise. Question 9 runs separately and adds a small value to the covariance diagonal.

## Folder structure

~~~text
gaussian-mixture-models-for-vowel-classification/
├── README.md
├── data/
│   ├── GMM_params_phoneme_01_k_03.npy
│   ├── GMM_params_phoneme_01_k_06.npy
│   ├── GMM_params_phoneme_02_k_03.npy
│   └── GMM_params_phoneme_02_k_06.npy
├── gaussian-mixture-models-for-vowel-classification-report.pdf
├── lab_08_gaussian_mixture_models_for_vowel_classification.ipynb
└── PB_data.npy
~~~
