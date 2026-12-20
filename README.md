# CIFAR-10 Image Classification: Comparing Four Model Types

Which kind of model is best at recognizing everyday objects in small images? This project trains and compares four classifiers on CIFAR-10 (10 classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck). Built for COMP 472 (Artificial Intelligence) at Concordia University. The full write-up is in [`report/472_Project_Report.pdf`](report/472_Project_Report.pdf).

**Stack:** Python · PyTorch · scikit-learn · NumPy · Jupyter

## Results

| Model | Best test accuracy |
|---|---|
| Decision tree (from scratch, depth 10) | 60.4% |
| Multi-layer perceptron (narrow, 256 units) | 67.1% |
| **CNN (VGG-style, 5 convolution layers)** | **83.3%** |

The CNNs clearly won. Moderate depth and small filters worked best: the 5-layer network beat the 11-layer and 13-layer versions, which started to overfit, and 2x2 filters beat 7x7 filters. All models confuse the same look-alike pairs (cat and dog, automobile and truck, airplane and ship).

Full CNN comparison:

| CNN | Test accuracy |
|---|---|
| 1 convolution layer | 68.9% |
| 3 layers | 81.1% |
| **5 layers** | **83.3%** |
| 11 layers | 81.9% |
| 11 layers, 2x2 filters | 82.1% |
| 11 layers, 7x7 filters | 79.8% |

## What's in the project

- **Gaussian Naive Bayes:** one version written from scratch and one with scikit-learn.
- **Decision tree:** a custom tree (Gini impurity, built with NumPy) compared with scikit-learn's at depths 3 to 50.
- **Multi-layer perceptron:** three PyTorch variants (base, deeper, narrower).
- **Convolutional neural networks:** six VGG-style PyTorch models that vary depth and filter size, trained directly on the images.

## How the data is prepared

- **Naive Bayes, decision tree and MLP:** 500 training and 100 test images per class. Each image is resized to 224x224, passed through a pretrained ResNet-18 to get a 512-number summary, then reduced to 50 numbers with PCA.
- **CNNs:** trained directly on the raw CIFAR-10 images.

## Repository layout

```
notebooks/   One notebook per model family (training and testing)
models/      Saved trained models for each family
report/      Final project report (PDF)
```

## Running it

1. Install Python 3 with `torch`, `torchvision`, `scikit-learn`, `numpy`, `matplotlib` and `jupyter`.
2. Open the notebook for the model you want in `notebooks/` (for example `CNN_testing.ipynb`).
3. Run all cells in order. CIFAR-10 downloads automatically through `torchvision`, and the saved models load from `models/`.

## Team

Waddah Daker, Joel Mwamba, Maria Bou-Sakr-El-Tayar
