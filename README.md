# Hybrid Attention-Based Traffic Flow Forecasting

![Python](https://img.shields.io/badge/Python-3.9-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-green)

## Overview
Traffic flow forecasting is essential for intelligent transportation systems to improve traffic management and congestion control.

This project proposes a **hybrid deep learning and machine learning framework** combining **Recursive Feature Elimination (RFE), Attention-based LSTM, and XGBoost regression** to accurately predict traffic flow.

---

# Model Performance

| Metric | Value |
|------|------|
| R² Score | **0.9717** |
| MAE | **42.03 veh/hr** |
| RMSE | **116.83 veh/hr** |
| MAPE | **11.79%** |

---

# Repository Navigation

### Dataset
📂 [Open Dataset Folder](./Data)

### Model Code
💻 [View Model Implementation](./Model)

### Results
📊 [View Prediction Results](./Results)

### Research Paper
📄 [Read Conference Paper](./Paper)

---

# Technologies Used

- Python  
- TensorFlow / Keras  
- XGBoost  
- Scikit-learn  
- Pandas  
- NumPy  
- Matplotlib  

---

# Installation

Clone the repository

```
git clone https://github.com/rohithreddy4183/traffic-flow-forecasting.git
```

Install dependencies

```
pip install -r requirements.txt
```

---

# Limitations
The current model is trained on historical data and does not dynamically update predictions using real-time traffic streams.

---

# Future Work
Future work will integrate **real-time traffic data and online learning** for adaptive traffic prediction.

---

# Author
**Rohith Reddy**  
Vignan's Foundation for Science, Technology & Research
