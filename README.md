# Guava Leaf Disease and Pest Damage Classification Dataset: Technical Validation

This repository contains the code used for the technical validation of the
Guava Leaf Disease and Pest Damage Classification Dataset.

**Dataset:** Mendeley Data, Version 2, https://doi.org/10.17632/n4td4ct2z4.2 (CC BY 4.0)

## Contents
- `guava-leaf-dataset-validation.ipynb`: the notebook with all code and saved outputs.
  - **Part A:** finds rotated or cropped copies and photos of the same leaf, and places them in groups (2,015 images in 1,495 groups).
  - **Part B:** splits the groups into training, validation and test subsets (70:15:15 within each class, no group in more than one subset), then fine-tunes ResNet50, DenseNet121 and EfficientNet-B0 and tests them.

## Results on the test subset
| Model | Accuracy (%) | Macro F1-score |
|---|---|---|
| ResNet50 | 96.04 | 0.9636 |
| DenseNet121 | 96.37 | 0.9672 |
| EfficientNet-B0 | 98.35 | 0.9853 |

## How to run
The notebook was run on Kaggle with an NVIDIA Tesla T4 GPU (PyTorch 2.11.0, Torchvision 0.26.0).
Download the dataset from the DOI above, add it to a Kaggle notebook (or any Python environment with a GPU),
and set the dataset path in the first cell of each part before running all cells.
