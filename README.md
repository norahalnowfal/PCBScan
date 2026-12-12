
# PCBScan

## PCB Defect Classification Using SVM and CNN

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

An Artificial Intelligence project for printed circuit board (PCB) image classification using Machine Learning and Deep Learning techniques.

Developed as part of the **CS432 – Artificial Intelligence** course at Qassim University.

## Project Overview

PCBScan explores automated PCB image classification by implementing and comparing two AI algorithms:

- **Support Vector Machine (SVM):** Uses Histogram of Oriented Gradients (HOG) for feature extraction.
- **Convolutional Neural Network (CNN):** Automatically learns visual features from PCB images.

Both models are evaluated using the same held-out test set to ensure a consistent performance comparison.

## Project Objectives

- Automate PCB image classification.
- Compare traditional machine learning and deep learning approaches.
- Evaluate model performance using multiple classification metrics.
- Assess model robustness under different image conditions.
- Improve prediction interpretability using Grad-CAM.

## Dataset

The project uses a publicly available PCB image dataset.

| Attribute | Description |
|---|---|
| Source | Kaggle |
| Dataset | Multiple Datasets on PCB Defects |
| Dataset Version | 1 |
| Image Size | 224 × 224 pixels |
| Classification | Binary Classification |
| Labels | Class 0 and Class 1 |
| Random Seed | 42 |

**Dataset Link:** [Multiple Datasets on PCB Defects](https://www.kaggle.com/datasets/jiafuwen77/multiple-datasets-on-pcb-defects)

## Project Workflow

### 1. Dataset and Preprocessing

- Dataset collection and loading.
- Image quality and integrity verification.
- Duplicate image detection and removal.
- Near-duplicate detection.
- Class distribution analysis.
- Image resizing and preprocessing.
- Training, validation, and testing splits.

### 2. SVM Model Implementation

- Grayscale image conversion.
- HOG feature extraction.
- SVM training using the RBF kernel.
- Hyperparameter tuning.
- Validation and final test evaluation.
- Model and results export.

### 3. CNN Model Implementation

- Automatic image feature extraction.
- CNN architecture development.
- Model training and validation.
- Early stopping.
- Training and validation curves.
- Final test predictions.

### 4. Model Evaluation and Comparison

- Performance metrics comparison.
- Confusion matrices.
- Misclassified image analysis.
- Training time comparison.
- Robustness testing.
- Model agreement analysis.

### 5. Model Explainability and Integration

- Grad-CAM visualization.
- Integrated image prediction demo.
- Comparison of individual model predictions.
- Human review recommendation when predictions disagree.

## Evaluation Metrics

The following metrics are used to evaluate and compare both models:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Confusion Matrix
- Training Time

## Experimental Results

### Model Performance Comparison

Comparison of SVM and CNN performance on the same held-out test dataset.

![Model Performance Comparison](images/overall_metrics.png)

### Confusion Matrices

Visualization of correct and incorrect classifications for both models.

![Confusion Matrices](images/confusion_matrices.png)

### CNN Learning Curves

Training and validation accuracy and loss throughout the CNN training process.

![CNN Learning Curves](images/cnn_learning_curves.png)

### Robustness Testing

Evaluation of model performance under challenging image conditions, including blur, low brightness, and Gaussian noise.

![Robustness Testing](images/robustness_comparison.png)

### Model Explainability – Grad-CAM

Visualization of image regions that influence CNN predictions.

![Grad-CAM Visualization](images/gradcam.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook | Interactive development and experimentation |
| Scikit-learn | SVM implementation and evaluation |
| TensorFlow and Keras | CNN development and training |
| Scikit-image | HOG feature extraction |
| NumPy | Numerical computations |
| Pandas | Data processing and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Pillow | Image processing |
| KaggleHub | Dataset loading |
| GitHub | Version control and collaboration |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/norahalnowfal/PCBScan.git
cd PCBScan
```

### 2. Install Jupyter Notebook

```bash
python -m pip install notebook
```

### 3. Launch Jupyter Notebook

```bash
python -m notebook
```

### 4. Run the Project

1. Open `PCBScan.ipynb`.
2. Select a Python kernel.
3. Run the notebook cells sequentially.
4. Allow the required libraries and dataset to be downloaded.
5. Review the generated results and visualizations.

The notebook automatically checks for missing Python libraries and attempts to install them.

## Project Structure

```text
PCBScan/
├── PCBScan.ipynb
├── README.md
└── images/
    ├── overall_metrics.png
    ├── confusion_matrices.png
    ├── cnn_learning_curves.png
    ├── robustness_comparison.png
    └── gradcam.png
```

## Generated Results

The notebook generates and exports:

- Trained models.
- Classification reports.
- Test predictions.
- Performance comparison metrics.
- Confusion matrices.
- Training curves.
- Robustness testing results.
- Grad-CAM visualizations.
- Experiment metadata.

The complete results are exported as:

`PCBScan_Complete_Results.zip`

## Ethical Considerations

- Incorrect classifications may result in missed defects or unnecessary material waste.
- Automated predictions should support rather than replace human inspection.
- Model reliability should be verified before real-world industrial deployment.
- Public datasets should be used responsibly and appropriately acknowledged.

## Limitations

- The semantic meanings of Class 0 and Class 1 have not been independently verified.
- Model performance may vary across different PCB datasets and imaging conditions.
- Grad-CAM highlights influential image regions rather than confirmed defect locations.
- Additional external validation is required before industrial deployment.

## Future Work

- Evaluate additional deep learning architectures.
- Expand the dataset using verified defect labels.
- Improve model generalization.
- Explore real-time PCB inspection.
- Develop a dedicated user interface.

## Version Control

GitHub is used to manage project development, track code changes, and document team contributions through commits, branches, and pull requests.

## Academic Information

**University:** Qassim University  
**College:** College of Computer  
**Course:** CS432 – Artificial Intelligence  
**Academic Year:** 2026–2027

This project was developed for academic and educational purposes.
