# Adversarial Robustness of Federated Learning for UAV Intrusion Detection in Satellite-Terrestrial Integrated Networks

This repository contains the official codebase for the paper: **"Adversarial Robustness of Federated Learning for UAV Intrusion Detection in Satellite-Terrestrial Integrated Networks."**

This repository offers a fully reproducible pipeline to assess the robustness of Federated Learning (FL) models against adversarial attacks. Using the UAVIDS-2025 dataset, we benchmark four lightweight architectures (MLP, 1D-CNN, GRU, and Autoencoder) against data poisoning (label flipping), model poisoning (weight scaling), backdoor, and Sybil attacks. We also evaluate the performance of Byzantine-robust aggregation algorithms (Krum, Multi-Krum, Trimmed Mean, Median) compared to standard FedAvg and the proposed FedDWM.

## Key Findings

*   **Centralized Performance:** When class imbalance is properly addressed using class-weighted loss and dynamic thresholding, all supervised models achieve excellent baseline performance (F1 > 99%).
*   **Architectural Stability in FL:** In the non-IID federated environment, deeper architectures (1D-CNN and GRU) suffer from severe client drift and fail to converge, whereas the MLP maintains a highly robust baseline (F1 = 96.19%, FPR = 10.08%).
*   **Vulnerability to Model Poisoning:** Under coordinated model poisoning (weight scaling), all supervised architectures (MLP, 1D-CNN, GRU) suffer catastrophic collapse, with their AUCs dropping to near-random guessing (~0.50). 
*   **Aggregator Defense:** Standard single-client Krum fails against this coordinated attack (AUC = 0.5000). However, **Multi-Krum** successfully filters poisoned updates for the MLP, preserving a non-trivial signal (AUC = 0.6609). 
*   **Autoencoder Resilience:** The unsupervised Autoencoder demonstrates high empirical resilience across all scenarios, maintaining an F1-score of 98.33% and an FPR of 4.74%, as its reconstruction-based methodology does not rely on a vulnerable supervised decision boundary.

## Repository Structure

*   `Main_Experiments.ipynb`: The primary Jupyter Notebook containing the full pipeline (preprocessing, model definitions, federated training loops, attack simulations, and aggregator defenses).
*   `results/tables/`: The generated CSV files for all tables in the manuscript (Centralized, Federated, and Aggregator defenses).
*   `results/figures/`: The generated ROC curves and per-round F1 degradation plots.

## Reproducibility Notes

All federated learning experiments were evaluated across **four distinct random seeds (42, 123, 2024, 7)** and eight communication rounds to ensure statistical significance. 

*   To simulate realistic non-IID data distributions, the training data is partitioned among 20 clients using label-sorting.
*   A dynamic threshold calibration mechanism is applied at every round to target a 10% False Positive Rate on a clean validation set, preventing artificial majority-class collapse.
*   The Aggregator Defense evaluation (Table 5) focuses on the MLP architecture, as it was the only supervised model to maintain a functional baseline signal in the federated environment to defend. 

## Setup and Execution

1. Clone this repository.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
