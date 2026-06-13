# Bayesian Network-Based Predictive Maintenance for NASA C-MAPSS Turbofan Engines

## Overview

This project presents an interpretable predictive maintenance framework for aircraft turbofan engines using the NASA C-MAPSS dataset. The approach combines signal processing, dimensionality reduction, Hidden Markov Models (HMM), and Bayesian Networks to assess engine health and estimate failure risk.

The current implementation focuses on the **FD002** subset, which contains multiple operating conditions and realistic degradation trajectories.

---

## Problem Statement

Aircraft engines degrade gradually over time, making early failure detection critical for safety and maintenance planning.

The objective of this project is to:

- Monitor engine degradation using sensor data.
- Generate a meaningful Health Score.
- Identify latent health states using HMM.
- Estimate failure risk through Bayesian Network inference.
- Support explainable predictive maintenance decisions.

---

## Dataset

**Dataset:** NASA C-MAPSS FD002

**Features:**
- Engine ID
- Cycle Number
- 3 Operational Settings
- 21 Sensor Measurements

**Characteristics:**
- Multiple operating conditions
- Multiple fault modes
- Run-to-failure engine trajectories

---

## Workflow

```text
FD002 Dataset
      ↓
RUL Generation
      ↓
EDA
      ↓
Operating Condition Analysis
      ↓
Condition-wise Normalization
      ↓
Sensor Selection
      ↓
Feature Engineering
      ↓
Feature Standardization
      ↓
PCA
      ↓
Health Score Generation
      ↓
Hidden Markov Model
      ↓
Health State Identification
      ↓
Bayesian Network
      ↓
Failure Risk Prediction
```

---

## Technology Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Scikit-Learn**
- **hmmlearn**
- **pgmpy**

---

## Key Outputs

- Remaining Useful Life (RUL)
- Engine Health Score
- Hidden Health States
- Bayesian Network Model
- Failure Probability Prediction

---

## Future Work

### FD003
- Extend the framework to FD003.
- Analyze degradation under a single operating condition with multiple fault modes.

### FD004
- Extend the framework to FD004.
- Validate model robustness under multiple operating conditions and multiple fault modes.

### Enhancements
- Dynamic Bayesian Networks (DBN)
- Real-time health monitoring
- Online inference and prediction
- Deep Learning–Bayesian hybrid models
- Explainable AI for maintenance recommendations

---