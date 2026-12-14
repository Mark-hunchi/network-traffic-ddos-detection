# colab-notebook
# DDoS Detection from Network Traffic

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Mark-hunchi/ddos-detection-ml/blob/main/Ddos_detection.ipynb)

A machine learning classification project that detects Distributed Denial-of-Service (DDoS) attacks from network flow traffic (`BENIGN` vs. `DDoS`) using Python and scikit-learn.

## Project Workflow

The notebook (`Ddos_detection.ipynb`) walks through an end-to-end supervised learning pipeline:

1. **Data Exploration & Cleaning:** Inspecting network traffic features, handling missing/infinite values, and preparing clean tabular inputs.
2. **Sampling & Exploratory Data Analysis (EDA):** Analyzing class distribution and traffic patterns across network flow attributes.
3. **Feature Engineering & Train/Test Split:** Splitting flow records into training and holdout test sets.
4. **Model Training & Comparison:** Evaluating multiple scikit-learn classifiers using cross-validation F1-score and test accuracy.
5. **Hyperparameter Tuning & Evaluation:** Optimizing the top-performing model and inspecting precision, recall, F1-score, and confusion metrics.
6. **Feature Importance & Stress Testing:** Identifying key predictive traffic features and testing model robustness without `Destination Port`.
7. **Model Serialization:** Exporting the trained model artifact (`ddos_model.joblib`) for reuse.

## Dataset

* **Input file:** `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` (CIC-IDS2017 DDoS subset)
* **Task:** Binary classification (`BENIGN` vs. `DDoS`)

## Tech Stack

* **Language:** Python 3
* **Libraries:** `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `joblib`
* **Environment:** Google Colab

## Getting Started

1. Click the **Open In Colab** badge at the top of this README (or open `Ddos_detection.ipynb` directly).
2. Upload `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` to the Colab runtime session (or mount Google Drive and update the file path).
3. Run all cells via **Runtime > Run all**.
