# README --- COMP 472 Decision Tree Classification on CIFAR-10




Read me file 


PROJECT OVERVIEW
The goal of this project is to evaluate different model performances on CIFAR-10






────────────────────────────────────────
 Gaussian Naives Bayes Algorithm
────────────────────────────────────────
COMP472-AI-Image-Classification/notebooks/Bayes_testing.ipynb - Notebook used to perform all experiments, load models, compute metrics, and generate confusion matrices for the GNB learning model.
COMP472-AI-Image-Classification/models/Bayes
Contains all saved models, such as:
gaussian_nb_scratch.pkl

gaussian_nb_sklearn.pkl

pca.pkl
LOAD MODELS
gaussian_nb_scratch.pkl

gaussian_nb_sklearn.pkl
pca.pkl
HOW TO RUN THE PROJECT
Run the unique cell in Bayes_testing.ipynb after uploading models
 
────────────────────────────────────────
Decision Tree
────────────────────────────────────────

COMP472-AI-Image-Classification/notebooks/Decision_Tree_Testing_Model.ipynb - Notebook used to perform all experiments, load models, compute metrics, and generate confusion matrices for decision trees.
COMP472-AI-Image-Classification/models/decision_tree
Contains all saved models, such as:
Sklearn_DT_3.pkl
Sklearn_DT_5.pkl
Sklearn_DT_10.pkl
Sklearn_DT_20.pkl
Sklearn_DT_30.pkl
Sklearn_DT_50.pkl
Custom_model_3.pkl
Custom_model_5.pkl
Custom_model_10.pkl
Custom_model_20.pkl
Custom_model_30.pkl
Custom_model_50.pkl

DATA PREPROCESSING WORKFLOW

Step 1: Load CIFAR-10
Use torchvision.datasets.CIFAR10.

Step 2: Filter Subset
Keep 500 training images and 100 testing images per class.

Step 3: Resize and Normalize
Images resized to 224×224 and normalized using ImageNet means and std.

Step 4: Feature Extraction
Pass images through a pretrained ResNet-18 with the final classification layer removed.
Output = 512-dimensional feature vector per image.

Step 5: PCA
Use PCA(n_components=50) to compress features from 512 to 50 dimensions.

 LOAD MODELS

Load saved model (.pk )
Sklearn_DT_3.pkl
Sklearn_DT_5.pkl
Sklearn_DT_10.pkl
Sklearn_DT_20.pkl
Sklearn_DT_30.pkl
Sklearn_DT_50.pkl
Custom_model_3.pkl
Custom_model_5.pkl
Custom_model_10.pkl
Custom_model_20.pkl
Custom_model_30.pkl
Custom_model_50.pkl
HOW TO RUN THE PROJECT
Run every cell in Decision_Tree_Testing_Model.ipynb in sequence after uploading models

────────────────────────────────────────
Multi-Layer Perceptron 
────────────────────────────────────────
COMP472-AI-Image-Classification/notebooks/mlp_472.ipynb  -Notebook used to perform all experiments, load models, compute metrics, and generate confusion matrices for the Multi-layer Perceptron model
COMP472-AI-Image-Classification/models/multilayer_perceptron
MLP_base.pth
MLP_deep.pth
MLP_small.pth

────────────────────────────────────────
Convolutional Neural Network
────────────────────────────────────────
COMP472-AI-Image-Classification/notebooks/CNN_testing.ipynb  -Notebook used to perform all experiments, load models, compute metrics, and generate confusion matrices for convolutional neural network
COMP472-AI-Image-Classification/models/convolutional_network
VGG1.pth
VGG3.pth
VGG5.pth
VGG11.pth
VGG11_kernel_2.pth
VGG11_kernel_7.pth 
DATA PREPROCESSING WORKFLOW

Step 1: Load CIFAR-10
Use torchvision.datasets.CIFAR10
 LOADING MODELS

Load saved model (.pth )
VGG1.pth
VGG3.pth
VGG5.pth
VGG11.pth
VGG11_kernel_2.pth
VGG11_kernel_7.pth 
HOW TO RUN THE PROJECT
Run every cell in CNN_testing.ipynb in sequence after uploading models

10. AUTHORS
Waddah Daker, 40233651
Joel Mwamba, 40239719
Maria Bou-Sakr-El-Tayar, 40200071

