
# AI System Design | Fall 2026

**University of Wyoming**

**Course:** AI System Design (EE 4800 / EE 5885)

**Student:** Imam Hussain

## Overview

This repository documents my practical coursework in artificial intelligence system design, machine learning, and Python-based model development at the University of Wyoming.

The work progresses from a basic classification system to neural network regression and transfer learning for image recognition.

The assignments emphasize the complete machine learning workflow: data preparation, model development, training, inference, evaluation, and interpretation.

## Repository Structure

```text
ai-system-design-fall-2026/
│
├── Assignment # 01/
│   └── Study spot recommendation system
│
├── Assignment # 02/
│   └── Regression model for exam score prediction
│
├── Assignment # 03/
│   └── Personalized image recognition with MobileNetV3
│
└── README.md
```

*The descriptions above summarize the folder contents; the exact notebook filenames are inside their respective directories.*

---

## Assignment 01 — Campus Study Spot Recommendation System

**Objective:** Develop a machine learning system that recommends whether a campus location is suitable for studying.

### Methodology

- Represent each study location using four features: noise level, seat availability, Wi-Fi quality, and walking time.
- Construct and inspect labeled training data.
- Train a Decision Tree Classifier using scikit-learn.
- Perform inference on new study locations.
- Convert numerical predictions into user-friendly recommendations.
- Evaluate model performance using unseen test data.

### Model

**Algorithm:** Decision Tree Classifier

**Input features:** Noise, seats, Wi-Fi quality, walking time

**Output classes:**
- `1` — STUDY HERE
- `0` — KEEP LOOKING

**Reported test accuracy:** 90%

### Technologies

Python, scikit-learn, NumPy

**Learning outcome:** Understanding the relationship between datasets, model training, inference, evaluation, and a complete AI application.

---

## Assignment 02 — Student Exam Score Prediction

**Source notebook:** AI System Design — Programming Lab 2

**Objective:** Train a regression model to predict a numerical exam score from synthetic student study-habit data.

### Methodology

- Generate and inspect a synthetic dataset of 300 student records.
- Use study hours, attendance, and sleep hours as input features.
- Normalize numerical inputs.
- Split the data into training, validation, and test subsets.
- Implement a linear regression model using PyTorch.
- Train the model using stochastic gradient descent and mean squared error.
- Monitor training and validation learning curves.
- Save the best model checkpoint.
- Evaluate predictions on an independent test set.

### Model

**Algorithm:** Linear regression using `torch.nn.Linear`

**Input features:** Study hours, attendance, sleep hours

**Target:** Numerical exam score

**Dataset:** 300 synthetic student records

**Data split:** 70% training, 15% validation, 15% testing

### Reported Results

| Evaluation Metric | Value |
|---|---:|
| Test MSE | 577.48 |
| Test RMSE | 24.03 score points |
| Test MAE | 22.30 score points |

These results illustrate regression evaluation and provide opportunities for further model improvement.

### Technologies

Python, PyTorch, NumPy, pandas, Matplotlib

**Learning outcome:** Understanding regression, neural network optimization, loss functions, dataset splitting, and generalization.

---

## Assignment 03 — Personalized Multi-Class Image Recognition

**Objective:** Develop a personalized five-class image recognition system using a pretrained MobileNetV3-Small network.

### Methodology

- Load the CIFAR-10 image dataset.
- Generate a personalized five-class classification problem.
- Apply the preprocessing pipeline associated with pretrained MobileNetV3-Small.
- Construct separate training, validation, and test datasets.
- Replace the pretrained classification layer with a five-class output layer.
- Perform classifier-head training followed by fine-tuning.
- Evaluate prediction accuracy and class-specific performance.
- Analyze the confusion matrix.
- Measure model size and inference latency for deployment considerations.

### Model

**Architecture:** MobileNetV3-Small

**Dataset:** CIFAR-10 subset

**Selected classes:** Automobile, Bird, Cat, Dog, Truck

**Training examples:** 2,000

**Validation examples:** 750

**Test examples:** 1,000

### Reported Results

| Evaluation Metric | Value |
|---|---:|
| Head-only test accuracy | 85.5% |
| Fine-tuned test accuracy | 86.3% |
| Saved model size | 5.94 MB |
| Approximate inference latency | 5.07 ms per image |

*Reported performance comes from the supplied notebook outputs and depends on the experimental environment.*

### Technologies

Python, PyTorch, Torchvision, MobileNetV3-Small, CIFAR-10, scikit-learn, Matplotlib

**Learning outcome:** Practical experience with pretrained neural networks, transfer learning, evaluation metrics, and deployment trade-offs.

---

## Technical Skills Developed

| Area | Concepts and Tools |
|---|---|
| Programming | Python, Jupyter Notebooks |
| Machine Learning | Classification, Regression, Decision Trees |
| Deep Learning | PyTorch, Neural Network Training |
| Computer Vision | Image Classification, MobileNetV3 |
| Model Evaluation | Accuracy, MSE, RMSE, MAE, Confusion Matrix |
| Data Processing | NumPy, pandas, Dataset Splitting |
| Visualization | Matplotlib |
| System Design | Inference Workflows, Performance Evaluation |

## Running the Notebooks

The assignments were developed in Python notebook environments.

To explore an assignment:

1. Open the relevant assignment folder.
2. Open the notebook (`.ipynb`) in Jupyter Notebook or Google Colab.
3. Install the dependencies required by that notebook.
4. Execute cells in their intended order.
5. Examine the outputs and evaluation results.

Some notebooks require external datasets, pretrained model weights, or compatible PyTorch installations.

## Connection to My Research Interests

My primary academic interests are in **semiconductor physics, materials science, and computational methods**.

The machine learning and AI system design skills developed through this coursework provide a foundation for future research involving semiconductor device modeling, electronic materials analysis, and data-driven scientific computing.

## Author

**Imam Hussain**

Graduate Student, University of Wyoming

[ORCID Research Profile](https://orcid.org/0009-0007-5435-1868)

## Academic Use

This repository contains coursework developed for educational purposes.

It is maintained as a private academic repository in accordance with applicable course policies.
