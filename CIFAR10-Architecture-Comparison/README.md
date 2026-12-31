# CIFAR-10 — Deep Learning Architecture Comparison

## Project Overview

This project presents a comparative analysis of three deep learning architectures for image classification on the CIFAR-10 dataset.

The study evaluates a Feedforward Neural Network (FNN), a Modified AlexNet architecture (CNN), and an ImageNet-pretrained Xception model using full fine-tuning.

The main objective is to investigate the impact of model architecture and transfer learning on classification performance, generalization, and computational complexity.

## Objectives

- Perform exploratory data analysis and data quality assessment.
- Build a reusable data preprocessing pipeline.
- Implement and train three deep learning architectures.
- Evaluate classification performance using multiple metrics.
- Analyze learning curves and generalization performance.
- Compare model complexity and classification errors.
- Investigate the effectiveness of transfer learning.

## Dataset

The project uses the CIFAR-10 dataset, containing 60,000 RGB images of size 32 × 32 pixels across 10 classes.

- Training dataset: 50,000 images before validation splitting
- Test dataset: 10,000 images
- Image dimensions: 32 × 32 × 3
- Number of classes: 10

**Classes:** Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

## Data Preprocessing

The data preparation pipeline includes:

- Dataset quality assessment
- Duplicate image detection
- Label validation
- Pixel value analysis
- Training and validation splitting
- Image normalization
- Dataset batching and prefetching

## Model Architectures

### 1. Feedforward Neural Network (FNN)

A fully connected neural network used as a baseline for evaluating classification performance without dedicated spatial feature extraction.

### 2. Modified AlexNet (CNN)

A modified convolutional architecture adapted to the CIFAR-10 image dimensions.

The architecture incorporates convolutional layers, pooling operations, batch normalization, and regularization techniques.

### 3. Xception — Transfer Learning

An ImageNet-pretrained Xception architecture adapted to CIFAR-10 using full fine-tuning.

Input images are resized to 192 × 192 pixels, and the original classification head is replaced with a custom classification head designed for the 10 target classes.

## Evaluation Metrics

The models are evaluated using:

- Test Accuracy
- Test Loss
- Macro Precision
- Macro Recall
- Macro F1-Score
- Confusion Matrix
- Generalization Gap
- Number of Model Parameters

## Experimental Results

| Architecture | Test Accuracy |
|---|---:|
| Feedforward Neural Network | 43.59% |
| Modified AlexNet | 85.90% |
| Xception — Full Fine-Tuning | **94.95%** |

The Xception model also achieved a Macro F1-Score of **94.93%**.

## Visualizations

The project includes the following visual analyses:

- Dataset distribution and sample images
- Training and validation learning curves
- Confusion matrices
- Prediction visualization
- Misclassified samples
- Model performance comparison
- Model complexity comparison

## Key Findings

- Convolutional architectures substantially outperformed the feedforward baseline.
- Modified AlexNet demonstrated the importance of spatial feature extraction.
- Full fine-tuning of Xception achieved the highest classification performance.
- The results demonstrate a trade-off between classification performance and computational complexity.

## Project Structure

```text
CIFAR10-Architecture-Comparison/
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocess.ipynb
│   ├── 03_FNN.ipynb
│   ├── 04_CNN.ipynb
│   ├── 05_Transfer_Learning.ipynb
│   └── 06_Model_Comparison.ipynb
├── results/
├── models/
├── requirements.txt
└── README.md
```

## Installation and Usage

1. Clone the repository.
2. Install the required Python libraries.
3. Run the EDA and preprocessing notebooks.
4. Train the individual model architectures.
5. Export the evaluation metrics and training histories.
6. Run the Model Comparison notebook.

## Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## Conclusion

The experimental results highlight the effectiveness of convolutional architectures and transfer learning for image classification.

Xception achieved the highest test accuracy and classification performance among the evaluated architectures. However, practical model selection should also consider computational efficiency, model complexity, and deployment requirements.

## Future Improvements

- Experiment with additional pretrained architectures.
- Compare partial and full fine-tuning strategies.
- Evaluate inference latency and memory consumption.
- Apply model optimization and quantization techniques.
- Deploy the trained model as an interactive image classification application.
