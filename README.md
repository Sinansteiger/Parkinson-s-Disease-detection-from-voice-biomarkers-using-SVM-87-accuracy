# 🧠 Parkinson's Disease Detection & Prediction System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-SVM-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Accuracy-87.18%25-brightgreen?style=for-the-badge"/>
</p>

<p align="center">
  A machine learning system that detects Parkinson's Disease from biomedical voice measurements using <strong>Support Vector Machine (SVM)</strong>.
</p>

---

## 📌 About The Project

Parkinson's Disease is a progressive neurological disorder affecting movement and speech. Early diagnosis significantly improves treatment outcomes. This project builds a binary classification model using **22 acoustic voice features** to predict whether a patient has Parkinson's Disease — achieving **87.18% accuracy** on unseen test data.

---

## 📊 Dataset

| Property | Details |
|---|---|
| **Source** | [UCI ML Repository – Parkinson's Dataset](https://archive.ics.uci.edu/ml/datasets/parkinsons) |
| **Samples** | 195 voice recordings |
| **Features** | 22 biomedical voice measurements |
| **Target** | `status`: 1 = Parkinson's, 0 = Healthy |
| **Class Distribution** | ~75% Parkinson's, ~25% Healthy |

### 🎙️ Key Features

| Feature Group | Features |
|---|---|
| **Frequency** | `MDVP:Fo(Hz)`, `MDVP:Fhi(Hz)`, `MDVP:Flo(Hz)` |
| **Jitter (variation in frequency)** | `MDVP:Jitter(%)`, `MDVP:Jitter(Abs)`, `MDVP:RAP`, `MDVP:PPQ`, `Jitter:DDP` |
| **Shimmer (variation in amplitude)** | `MDVP:Shimmer`, `MDVP:Shimmer(dB)`, `Shimmer:APQ3/5`, `Shimmer:DDA` |
| **Noise Ratios** | `NHR`, `HNR` |
| **Nonlinear Dynamics** | `RPDE`, `D2`, `DFA`, `spread1`, `spread2`, `PPE` |

---

## 🔬 Methodology

```
Raw CSV Data
     │
     ▼
Exploratory Data Analysis (EDA)
  • Distribution plots
  • Correlation heatmap
  • Class balance check
     │
     ▼
Preprocessing
  • Drop non-numeric column (name)
  • Separate features (X) and target (Y)
  • Train/Test split (80/20)
  • StandardScaler normalization
     │
     ▼
Model Training
  • Support Vector Machine (SVM)
  • Linear kernel
     │
     ▼
Evaluation & Prediction System
  • Accuracy on training & test data
  • Real-time input prediction
  • Model saved with Pickle
```

---

## 📈 Results

| Dataset | Accuracy |
|---|---|
| 🏋️ Training | **88.46%** |
| 🧪 Test | **87.18%** |

The model generalizes well — the small gap between training and test accuracy indicates minimal overfitting.

---

## 🗂️ Project Structure

```
parkinsons-detection/
│
├── 📓 Parkinson_Detection_and_Predictivation_System.ipynb   # Main notebook
├── 📄 parkinsons.csv                                         # Dataset
└── 📄 README.md                                              # Documentation
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### Run

```bash
git clone https://github.com/YOUR_USERNAME/parkinsons-detection.git
cd parkinsons-detection
jupyter notebook Parkinson_Detection_and_Predictivation_System.ipynb
```

---

## 🛠️ Tech Stack

- **Language:** Python 3.12
- **ML:** Scikit-learn (SVM, StandardScaler, train_test_split)
- **Data:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Model Export:** Pickle
- **Environment:** Jupyter Notebook

---

## 📚 References

- Little, M.A. et al. (2007). *Exploiting Nonlinear Recurrence and Fractal Scaling Properties
  for Voice Disorder Detection.* BioMedical Engineering OnLine.
- [UCI ML Repository – Parkinson's Dataset](https://archive.ics.uci.edu/ml/datasets/parkinsons)

---

### 🔬 Related Work by the Author

- **Akça, S.B.** (2026). *Sensor Technologies in Parkinson's Disease Diagnosis.*
  A comprehensive review covering motor biomarker sensors (IMU, EMG, accelerometer),
  neurophysiological sensors (EEG, ERG), molecular biosensors (aptamer-based, antibody-based,
  nanomaterial-supported optical sensors), and multimodal AI/ML fusion systems.

- **Akça, S.B.** (2025). *LC DNA Aptamer Optical Biosensor for Diagnosing Parkinson's Disease
  by α-syn Analysis.*
  Design and methodology of a liquid crystal-based optical biosensor using DNA aptamers
  (F5R1, Kd = 2.4 nM) on porous silicon membranes for sensitive detection of
  alpha-synuclein in saliva samples.
---

## 🙋 Author

**Sinan Berke AKÇA**
- GitHub: [@Sinansteiger](https://github.com/Sinansteiger)
- LinkedIn: [linkedin.com/in/sinan-berke-akça-623716256](https://www.linkedin.com/in/sinan-berke-akça-623716256)
