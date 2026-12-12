# PCBScan

### PCB Defect Classification Using SVM and CNN

An Artificial Intelligence project for printed circuit board (PCB) image classification using Machine Learning and Deep Learning techniques.

Developed as part of the **CS432 – Artificial Intelligence** course at Qassim University.

## Project Overview

PCBScan explores automated PCB image classification by comparing two AI algorithms:

- **Support Vector Machine (SVM)** with Histogram of Oriented Gradients (HOG) features.
- **Convolutional Neural Network (CNN)** for automatic image feature learning.

Both models are evaluated using the same held-out test set to ensure a consistent comparison.

## Dataset

- **Source:** [Multiple Datasets on PCB Defects – Kaggle](https://www.kaggle.com/datasets/jiafuwen77/multiple-datasets-on-pcb-defects)
- **Dataset Version:** 1
- **Image Size:** 224 × 224 pixels
- **Classification:** Binary classification (Class 0 and Class 1)
- **Random Seed:** 42

## Project Workflow

1. Dataset Collection and Preprocessing
2. SVM Model Implementation and Hyperparameter Tuning
3. CNN Model Implementation and Training
4. Model Evaluation and Performance Comparison
5. Model Explainability and Integration

## Key Features

- Image quality and integrity verification.
- Duplicate detection and dataset cleaning.
- HOG feature extraction.
- SVM hyperparameter optimization.
- CNN training with early stopping.
- Model performance comparison.
- Confusion matrices and error analysis.
- Robustness testing against blur, low brightness, and Gaussian noise.
- Model agreement analysis.
- Grad-CAM visualization for CNN explainability.
- Integrated image prediction demo.
- Human review recommendation when model predictions disagree.

## Evaluation Metrics

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Confusion Matrix
- Training Time

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Interactive development environment |
| Scikit-learn | SVM and model evaluation |
| TensorFlow & Keras | CNN implementation |
| Scikit-image | HOG feature extraction |
| NumPy & Pandas | Data processing |
| Matplotlib & Seaborn | Data visualization |
| Pillow | Image preprocessing |
| GitHub | Version control and collaboration |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/norahalnowfal/PCBScan.git
cd PCBScan
```

Install Jupyter Notebook:

```bash
pip install notebook
```

Launch Jupyter Notebook:

```bash
python -m notebook
```

Open `PCBScan.ipynb` and execute the cells sequentially.

The notebook checks for missing Python libraries and attempts to install them automatically. The dataset can be downloaded through KaggleHub or loaded from a local directory.

## Project Structure

```text
PCBScan/
├── PCBScan.ipynb
└── README.md
```

## Generated Results

The notebook exports trained models, evaluation metrics, predictions, visualizations, and experiment metadata into the `PCBScan_Complete_Results` directory and a ZIP archive.

## Ethical Considerations and Limitations

- Incorrect classifications may lead to missed defects or unnecessary waste.
- The semantic meanings of Class 0 and Class 1 have not been independently verified.
- Grad-CAM highlights influential image regions rather than confirmed defect locations.
- Human review and external validation are recommended before real-world deployment.

## Academic Purpose

This project was developed for educational and research purposes as part of the CS432 Artificial Intelligence course.

**Qassim University – College of Computer**
