**Name:** Tasnuba Tasnim

**Student ID:** 2671508

**Course:** ICT 6700 — Special Study in Information and Communication Technology - Federated AI Security for Healthcare

## Assignment 1: Heart Disease Prediction Using Machine Learning

### Access Links

* [Source code](assignment%201/Task_1_Disease_Prediction_Using_ML.ipynb)
* [Google Colab](https://colab.research.google.com/drive/1nRbIuskAtpRV02E6UM3h6ZXJr4XjgkfH?usp=sharing)

### Dataset

Kaggle Heart Disease Dataset: `johnsmith88/heart-disease-dataset`

Target: `0 = No Heart Disease`, `1 = Heart Disease`

### Phases

* **Data Preparation:** Download and clean the dataset, check missing values and duplicates, encode categorical features, split the data, and apply `StandardScaler`.
* **Model Training:** Train Support Vector Machine (SVM) and Logistic Regression models.
* **Evaluation:** Compare Accuracy, Precision, Recall, F1-score, Confusion Matrix, and ROC-AUC, and save plots in the `result` folder.
* **Final Comparison:** Identify the better-performing model.

## Assignment 2: Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

### Access Links

* [Source code](assignment%202/Assignment%202.ipynb)
* [Google Colab](https://colab.research.google.com/drive/1BuItlK1WQqVwYGenaLCcGBKaNKj2t2bG?usp=sharing)

### Dataset

Kaggle MIT-BIH Heartbeat dataset: `shayanfazeli/heartbeat`

The ECG signals are pre-segmented into 187-sample heartbeats and classified into five arrhythmia classes:

`N = Normal`, `S = Supraventricular`, `V = Ventricular`, `F = Fusion`, `Q = Unknown`

### Work Completed

* Preprocess and normalize ECG samples using the Kaggle train/test split.
* Create five simulated hospitals using IID and Non-IID (Dirichlet) partitions.
* Train a 1D-CNN using FedAvg federated learning.
* Compare Federated IID, Federated Non-IID, and centralized training.
* Evaluate Accuracy, Macro/Weighted Precision, Recall and F1-score, ROC-AUC, PR-AUC, Confusion Matrices, and round-wise performance.
* Compare the performance gap between IID and Non-IID hospital data.

## Assignment 3: Zero-Knowledge Proofs and Oblivious Transfer in Federated Learning

### Access Links

* [Source code](assignment%203/assignment%203.ipynb)
* [Google Colab](https://colab.research.google.com/drive/1ynaPFQyVW9cE5eNOMNoqrpC8HBBMCEg0?usp=sharing)

### Dataset

Kaggle MIT-BIH Heartbeat dataset: `shayanfazeli/heartbeat`

The ECG preprocessing and hospital setup use 10 simulated hospitals, five heartbeat classes, 187 ECG samples per heartbeat, and a Non-IID Dirichlet partition.

### Work Completed

* Implement zero-knowledge proof verification for submitted model updates.
* Apply model-update norm validation and reject invalid or changed updates.
* Implement Oblivious Transfer for privately delivering selected model parameter packages to hospitals.
* Compare three federated-learning experiments:

  1. FedAvg only
  2. FedAvg with Zero-Knowledge Proofs
  3. FedAvg with Zero-Knowledge Proofs and Oblivious Transfer

* Evaluate classification metrics, confusion matrices, update rejection behavior, proof processing time, and OT time and communication overhead.
* Save generated charts and images in the `result` folder.
