# Simplicial_TNN_MRI_image-classification
Code for superpixel-based medical image classification with topological neural networks on simplicial complexes (SAN, SCCN, SCCNN), compared with a ResNet18 trained from scratch, on brain MRI and breast MRI datasets.
This repository contains the code associated with the manuscript "Topological deep learning for medical image classification: A study conducted on brain and breast cancer datasets".

# Datasets
The experiments were conducted on two medical image datasets:
Brain tumor MRI: 800 images (392 tumor, 408 healthy)
Breast cancer MRI: 1,400 images (700 cancer, 700 non-cancer)
The original image datasets are not included in this repository.
The datasets used in this study are publicly available from their original sources:
The Breast Cancer Patients MRI's https://www.kaggle.com/datasets/uzairkhan45/breast-cancer-patients-mris.
Brain Cancer Detection MRI images https://www.kaggle.com/datasets/hamzahabib47/brain-cancer-detection-mri-images.

# Methodology
The pipeline consists of:
Image preprocessing and superpixel segmentation (SLIC). Brain MRI: 128 × 128 pixels, 100 segments. Breast MRI: 224 × 224 pixels, 200 segments.
Construction of a superpixel-based simplicial complex using TopoNetX.
Extraction of node, edge and triangle features, and computation of the incidence matrices and Hodge Laplacians.
Training and evaluation of four models:
Simplicial Attention Network (SAN)
Simplicial Complex Convolutional Network (SCCN)
Simplicial Complex Convolutional Neural Network (SCCNN)
ResNet18 trained from scratch (baseline)
Each model is trained and tested on five stratified 70/15/15 splits (seeds 42 to 46), with hyperparameters selected by Optuna.
The notebook also contains the SAN ablation study, the leakage audit between test and training/validation images, and the analysis of the results.

# Software
The main Python libraries used in the study include:
Python
PyTorch and torchvision
TopoNetX and TopoModelX
Optuna
NumPy, SciPy, pandas
scikit-learn
scikit-image
Mahotas
NetworkX
Specific package versions are provided in the requirements.txt file.
Python version when the code was executed: 3.13.16.
The notebook was written for Google Colab: it mounts Google Drive and uses /content paths, which should be adapted when running it elsewhere.

# Repository Structure
```text
.
├── LICENSE 
├── README.md
├── TNNs_vs_ResNet18_Brain_Breast_cancer.ipynb
└── requirements.txt
```
# How to run
Download the datasets from the links above.
Open the notebook and adapt the dataset and output paths at the top of the cells.
Run the cells in order. Each model is run once per seed (SPLIT_SEED and RUN_SEED, values 42 to 46).

# Reproducibility
The code is provided to support the reproducibility of the methods and experiments described in the manuscript. The datasets themselves are not redistributed here. Users should obtain the corresponding datasets from their original sources and adapt the dataset paths in the notebook as required.
All random number generators are seeded, and deterministic algorithms are enabled where available. Results can still differ slightly between hardware and library versions.

# License
The code in this repository is released under the MIT License (see the LICENSE file).
The datasets are not part of this repository and remain subject to the licenses of their original sources.

*Citation*
If you use this code or methodology in your research, please cite the associated manuscript:
> N. Abi Saad et al., "Topological deep learning for medical image classification: A study conducted on brain and breast cancer datasets".
A DOI will be added here when available.
