# ANN for Iris Dataset - PyTorch Implementation

## Project Overview
A simple PyTorch neural network to classify iris flowers into 3 species (setosa, versicolor, virginica) using 4 features (sepal length/width, petal length/width).

## Requirements
- Python 3.8+
- PyTorch
- scikit-learn
- NumPy

## Installation
1. Install packages:
```bash
pip install torch scikit-learn numpy pandas matplotlib jupyter
```

2. Download/clone this repository

## How to Use
Open the notebook:
```bash
jupyter notebook ANN_iris_dataset.ipynb
```


Or run in Google Colab by uploading the notebook.

## Model Architecture
- Input Layer: 4 neurons (4 features)
- Hidden Layer 1: 32 neurons with ReLU activation
- Hidden Layer 2: 16 neurons with ReLU activation  
- Output Layer: 3 neurons (3 classes)

## Training Details
- Optimizer: SGD
- Learning Rate: 0.1
- Loss: CrossEntropyLoss
- Batch Size: 15
- Epochs: 20
- Train-Test Split: 80-20

## Results
The model achieves high accuracy (>90%) on the test set. The notebook includes:
- Data preprocessing and standardization
- Model training with loss tracking
- Test set evaluation
- Accuracy calculation

## Files
- `ANN_iris_dataset.ipynb` - Main Jupyter notebook
- `README.md` - This file

## Quick Start in Colab
1. Upload `ANN_iris_dataset.ipynb` to Google Colab
2. Run all cells
3. No additional setup needed - Colab has all dependencies

## Notes
- Clear notebook outputs before committing to reduce file size
- Model weights are not saved by default (add code to save/load if needed)
- Simple demonstration - can be extended with more layers, dropout, etc.