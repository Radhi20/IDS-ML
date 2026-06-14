# Network Intrusion Detection System using Machine Learning

A machine learning-based Network Intrusion Detection System (IDS) that automatically classifies network traffic as normal or malicious using the KDD Cup 1999 dataset.

## Overview

This project bridges **cybersecurity** and **artificial intelligence** by training a Random Forest classifier to detect four categories of network attacks in real-time traffic data.

## Attack Categories Detected

| Category | Description | Examples |
|---|---|---|
| **DoS** | Denial of Service | neptune, smurf, teardrop |
| **Probe** | Network scanning | portsweep, nmap, satan |
| **R2L** | Remote to Local | guess_passwd, ftp_write |
| **U2R** | User to Root | buffer_overflow, rootkit |
| **Normal** | Legitimate traffic | — |

## Results

| Metric | Score |
|---|---|
| Overall Accuracy | **99.99%** |
| DoS F1-Score | **1.00** |
| Probe F1-Score | **1.00** |
| R2L F1-Score | **0.98** |
| U2R F1-Score | **0.80** |

> Note: U2R achieves lower performance due to class imbalance (only 52 samples in the dataset), reflecting the real-world difficulty of detecting privilege escalation attacks.

## Dataset

- **Source:** KDD Cup 1999 — [Kaggle](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data)
- **Size:** 494,021 network connections
- **Features:** 41 features per connection (duration, protocol, bytes transferred, flags, etc.)

## Tech Stack

- **Python 3**
- **Pandas** — data manipulation
- **NumPy** — numerical computation
- **Scikit-learn** — machine learning (Random Forest)
- **Matplotlib / Seaborn** — visualization
- **Jupyter Notebook** — development environment

## Project Structure

```
IDS-ML/
├── data/
│   └── kddcup.data_10_percent
├── notebooks/
│   └── exploration.ipynb
├── models/
│   └── random_forest_ids.pkl
└── README.md
```

## Key Findings

- **count** (connections to same host in last 2 seconds) is the most decisive feature — DoS attacks generate thousands of rapid connections
- **dst_bytes = 0** is a strong DoS indicator — the victim stops responding
- **logged_in** status strongly separates R2L and U2R attacks from normal traffic
- Class imbalance in U2R category remains a challenge, reflecting real-world scarcity of such attacks

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/IDS-ML.git
cd IDS-ML
```

### 2. Install dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter joblib
```

### 3. Launch Jupyter
```bash
python -m notebook
```

### 4. Open and run
Open `notebooks/exploration.ipynb` and run all cells.

## Author

**Radhi** — M1 Information Systems Security (SSI), USTHB  
Cybersecurity + Artificial Intelligence

---

*This project was developed as part of a personal initiative to bridge cybersecurity expertise with machine learning, in preparation for a Master's in AI.*
