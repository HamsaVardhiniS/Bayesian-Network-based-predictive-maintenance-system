# Bayesian Network-Based Predictive Maintenance for NASA C-MAPSS Turbofan Engines

## Overview

This project presents an interpretable predictive maintenance framework for aircraft turbofan engines using the NASA C-MAPSS dataset. The approach combines signal processing, dimensionality reduction, Hidden Markov Models (HMM), and Bayesian Networks to assess engine health and estimate failure risk.

The framework has been successfully implemented and evaluated on **FD001** and **FD002** subsets of the C-MAPSS dataset, covering both single and multiple operating condition scenarios.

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

**Dataset:** NASA C-MAPSS

### FD001
- Single operating condition
- Single fault mode
- Run-to-failure engine trajectories

### FD002
- Multiple operating conditions
- Single fault mode
- More complex degradation behavior

**Features:**
- Engine ID
- Cycle Number
- 3 Operational Settings
- 21 Sensor Measurements

---

## Workflow

```text
NASA C-MAPSS Dataset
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
