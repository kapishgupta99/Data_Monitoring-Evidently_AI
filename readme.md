# 📊 Lab 1 - Data Drift Analysis using Evidently AI

## 📌 Overview

This project focuses on **data drift detection and analysis** using the **Evidently AI library**. The goal is to compare two subsets of the same dataset and identify statistical differences in feature distributions.

The analysis is performed on the **Adult Census Income dataset** from OpenML.

---

## 📂 Dataset

- **Source:** OpenML (via `sklearn.datasets`)
- **Dataset:** Adult Census Income Dataset
- **Task Context:** Predict whether income exceeds $50K/year
- **Usage in this lab:** Drift detection (not just prediction)

---

## 🎯 Objectives

- Understand and detect **data drift**
- Compare **reference vs current datasets**
- Use **Evidently AI** for automated reporting
- Interpret drift results and feature-level changes

---

## ⚙️ Methodology

### 1. Data Loading

- Dataset loaded using:
  ```python
  datasets.fetch_openml(name='adult')
  ```
