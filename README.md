
# PCBScan

## PCB Defect Classification Using SVM and CNN

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

An Artificial Intelligence project for printed circuit board (PCB) image classification using Machine Learning and Deep Learning techniques.

Developed as part of the **CS432 – Artificial Intelligence** course at Qassim University.

The final experiments were successfully executed using a local Jupyter Notebook environment.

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
- Explore a human-assisted decision-making approach through model agreement.

## Dataset

The project uses a publicly available PCB image dataset.

| Attribute | Description |
|---|---|
| Source | Kaggle |
| Dataset | Multiple Datasets on PCB Defects |
| Dataset Version | 1 |
| Original Images | 18,498 |
| Images After Cleaning | 18,412 |
| Image Size | 224 × 224 pixels |
| Classification | Binary Classification |
| Labels | Class 0 and Class 1 |
| Random Seed | 42 |

**Dataset Link:** [Multiple Datasets on PCB Defects](https://www.kaggle.com/datasets/jiafuwen77/multiple-datasets-on-pcb-defects)

### Dataset Split

| Subset | Images | Percentage |
|---|---:|---:|
| Training | 12,876 | 69.93% |
| Validation | 2,770 | 15.04% |
| Testing | 2,766 | 15.02% |
| **Total** | **18,412** | **100%** |

The original dataset split is preserved in `split_manifest.csv` to support reproducibility across execution environments.

## Project Workflow

### 1. Dataset and Preprocessing

- Dataset collection and loading.
- Image quality and integrity verification.
- Duplicate image detection and removal.
- Near-duplicate detection using perceptual hashing.
- Class distribution analysis.
- Image resizing and preprocessing.
- Group-aware training, validation, and testing splits.
- Dataset split verification.

### 2. SVM Model Implementation

- Grayscale image conversion.
- HOG feature extraction.
- SVM training using the RBF kernel.
- Hyperparameter tuning.
- Validation and final test evaluation.
- Intermediate feature and model checkpointing.
- Model and results export.

#### SVM Hyperparameter Tuning

| C | Validation Macro F1-score |
|---:|---:|
| 1 | 81.68% |
| **10** | **82.02%** |
| 100 | 81.55% |

The model with **C = 10** was selected based on its validation Macro F1-score.

### 3. CNN Model Implementation

- Automatic image feature extraction.
- CNN architecture development.
- Model training and validation.
- Early stopping and model checkpointing.
- Training and validation curves.
- Final test predictions.

#### CNN Training Configuration

| Parameter | Value |
|---|---|
| Input Shape | 224 × 224 × 3 |
| Convolutional Layers | 3 |
| Trainable Parameters | 58,929 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Batch Size | 32 |
| Maximum Epochs | 20 |
| Dropout | 0.3 |
| Loss Function | Binary Cross-Entropy |
| Output Activation | Sigmoid |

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

The following results were obtained from the final local Jupyter Notebook execution using the same held-out test set of 2,766 images.

### Model Performance Comparison

| Metric | SVM | CNN |
|---|---:|---:|
| Accuracy | 80.66% | **83.26%** |
| Macro Precision | 80.65% | **83.27%** |
| Macro Recall | 80.66% | **83.22%** |
| Macro F1-score | 80.65% | **83.24%** |

CNN achieved higher performance across all four classification metrics, improving accuracy by 2.60 percentage points compared with SVM.

![Model Performance Comparison](images/overall_metrics.png)

### Confusion Matrices

| Result | SVM | CNN |
|---|---:|---:|
| Correct Predictions | 2,231 | 2,303 |
| Incorrect Predictions | 535 | 463 |
| Total Test Images | 2,766 | 2,766 |

CNN correctly classified 72 more test images than SVM.

![Confusion Matrices](images/confusion_matrices.png)

### CNN Learning Curves

The CNN completed 20 training epochs, with the lowest validation loss achieved at epoch 20.

| Metric | Final Epoch |
|---|---:|
| Training Accuracy | 83.72% |
| Validation Accuracy | 83.32% |
| Training Loss | 0.3601 |
| Validation Loss | 0.3479 |

The training and validation curves show consistent improvement without clear evidence of substantial overfitting during the observed training period.

![CNN Learning Curves](images/cnn_learning_curves.png)

### Error Analysis

Misclassified images were examined to explore potential model weaknesses and challenging visual patterns.

#### SVM Misclassified Images

![SVM Error Analysis](images/svm_errors.png)

#### CNN Misclassified Images

![CNN Error Analysis](images/cnn_errors.png)

### Training Time Comparison

The final experiments were executed on a local Windows computer using an Intel CPU without GPU acceleration.

| Model | Observed Training Time |
|---|---:|
| SVM (C = 10) | 2,086.05 seconds |
| CNN | 2,147.55 seconds |

SVM timing includes only the selected model's fitting time, while CNN timing includes training and validation. SVM feature extraction and hyperparameter tuning are not included in the reported SVM time.

Therefore, these values should not be interpreted as a comprehensive comparison of computational efficiency.

![Training Time Comparison](images/training_times.png)

### Robustness Testing

Both models were evaluated under simulated camera conditions, including blur, low brightness, and Gaussian noise.

![Robustness Examples](images/robustness_examples.png)

| Image Condition | SVM Accuracy | CNN Accuracy |
|---|---:|---:|
| Original | 80.66% | **83.26%** |
| Blur | 75.92% | **79.39%** |
| Low Brightness | **80.80%** | 65.51% |
| Gaussian Noise | 50.58% | **76.39%** |

CNN demonstrated stronger robustness against blur and Gaussian noise, while SVM performed better under the tested low-brightness condition.

![Robustness Testing](images/robustness_comparison.png)

### Model Agreement and Human Review

A model agreement strategy was evaluated to explore how combining both predictions could support human-assisted inspection.

| Agreement Category | Images | Percentage |
|---|---:|---:|
| Both Correct | 1,963 | 70.97% |
| Both Wrong | 195 | 7.05% |
| Disagree | 608 | 21.98% |

- **Model Agreement Rate:** 78.02%
- **Proposed Human Review Rate:** 21.98%
- **Accuracy Among Agreed Cases:** 90.96%

When both models agree, their shared prediction is proposed. When they disagree, the image is flagged for human review.

Model agreement does not guarantee prediction correctness.

![Model Agreement](images/agreement.png)

### Model Explainability – Grad-CAM

Grad-CAM visualizations highlight image regions that influence CNN predictions, supporting model interpretability and qualitative analysis.

Highlighted regions should not be interpreted as verified defect locations.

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
| Joblib | Model persistence |
| GitHub | Version control and collaboration |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/norahalnowfal/PCBScan.git
cd PCBScan
```

Repository access is required if the repository is private.

### 2. Install Jupyter Notebook

```bash
python -m pip install notebook
```

### 3. Launch Jupyter Notebook

```bash
python -m notebook
```

### 4. Run the Project

1. Ensure `PCBScan.ipynb` and `split_manifest.csv` are located in the same directory.
2. Open `PCBScan.ipynb`.
3. Select a Python kernel.
4. Run the notebook cells sequentially.
5. Allow the required libraries and dataset to be downloaded.
6. Review the generated results and visualizations.

The notebook automatically checks for missing Python libraries and attempts to install them.

### Checkpointing and Reproducibility

The notebook includes:

- A fixed dataset split using `split_manifest.csv`.
- Dataset integrity and split verification.
- Local caching of extracted HOG features.
- Automatic saving and reuse of completed SVM models.
- CNN best-model checkpointing.
- CNN training backup and restoration.

These mechanisms reduce unnecessary recomputation if execution is interrupted.

Training results and execution times may vary across hardware, operating systems, and library versions.

## Project Structure

```text
PCBScan/
├── PCBScan.ipynb
├── split_manifest.csv
├── README.md
└── images/
    ├── overall_metrics.png
    ├── confusion_matrices.png
    ├── cnn_learning_curves.png
    ├── robustness_comparison.png
    ├── robustness_examples.png
    ├── gradcam.png
    ├── agreement.png
    ├── training_times.png
    ├── svm_errors.png
    └── cnn_errors.png
```

## Generated Results

The notebook generates and exports:

- Trained SVM and CNN models.
- Hyperparameter tuning results.
- Classification reports.
- Test predictions.
- Performance comparison metrics.
- Confusion matrices.
- Training curves.
- Misclassified image visualizations.
- Robustness testing results.
- Model agreement analysis.
- Human review queue.
- Grad-CAM visualizations.
- Integrated prediction results.
- Experiment metadata.

The complete results are exported as:

`PCBScan_Complete_Results.zip`

Large trained model files and generated result archives are stored locally rather than committed directly to the repository.

## Ethical Considerations

- Incorrect classifications may result in missed defects or unnecessary material waste.
- Automated predictions should support rather than replace human inspection.
- Model agreement should not be treated as proof of correctness.
- Model reliability should be verified before real-world industrial deployment.
- Public datasets should be used responsibly and appropriately acknowledged.

## Limitations

- The semantic meanings of Class 0 and Class 1 have not been independently verified.
- Image resizing may remove small visual details.
- Model performance may vary across different PCB datasets and imaging conditions.
- Simulated image distortions do not establish real-world industrial reliability.
- Grad-CAM highlights influential image regions rather than confirmed defect locations.
- Additional external validation is required before industrial deployment.

## Future Work

- Evaluate additional deep learning architectures.
- Expand the dataset using verified defect labels.
- Improve model generalization.
- Investigate additional robustness techniques.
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
