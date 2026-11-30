
# Scene Change Detection

Deep Learning-based satellite image change detection using U-Net and PyTorch.

## Project Overview

This project aims to detect changes between two satellite images captured at different times.

Given two images of the same geographical area, the model learns to identify changed regions and generates a binary change map.

## Dataset

- Dataset: LEVIR-CD
- Input: Before and after satellite image pairs
- Ground Truth: Binary change masks

## Technologies

- Python
- PyTorch
- NumPy
- OpenCV
- Matplotlib
- Google Colab

## Methodology

1. Load and preprocess satellite image pairs.
2. Normalize images and prepare binary change masks.
3. Concatenate before and after images as a 6-channel input.
4. Train a U-Net model for binary change segmentation.
5. Evaluate predictions using Precision, Recall, F1-score and IoU.

## Project Structure

```text
scene-change-detection/
├── notebooks/
├── src/
├── results/
├── README.md
├── requirements.txt
└── .gitignore
```

## Project Status

Currently under development.

## Author

Software Engineering Student | AI & Machine Learning
