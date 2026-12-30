# Feedforward Neural Networks

- [Start with the lab notebook](lab_06_feedforward_neural_networks.ipynb)
- [Written answers to the notebook questions](feedforward-neural-networks-report.pdf)

Follow the notebook from the XOR example to the Iris experiments. The PDF answers the three questions on weight initialisation, XOR and the effect of hidden-layer size.

## Overview

This notebook starts with the XOR problem and moves on to classifying Iris species. I implemented backpropagation for a small feedforward network, then used PyTorch to see how changing the number of hidden neurons affects an Iris classifier.

## Implementation

- Implemented the backward pass and trained the feedforward network on XOR.
- Trained a single-hidden-layer multilayer perceptron with cross-entropy loss on Iris.
- Compared models with 1, 2, 4, 8, 16 and 32 hidden neurons on the same test split.

## Results

In the saved run, test accuracy varied across the smaller networks. The models with 8, 16 and 32 hidden neurons each achieved 96.67% test accuracy.

## Running the lab

Install the dependencies from the [module requirements](../../requirements.txt) and run the notebook from this folder.

## Folder structure

~~~text
feedforward-neural-networks/
├── README.md
├── feedforward-neural-networks-report.pdf
└── lab_06_feedforward_neural_networks.ipynb
~~~
