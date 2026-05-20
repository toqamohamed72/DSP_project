# ECG Arrhythmia Detection — DSP Project

A signal processing and machine learning pipeline for detecting cardiac arrhythmias from ECG signals using the MIT-BIH Arrhythmia Database.

---

## Project Overview

This project applies **Digital Signal Processing (DSP)** techniques alongside **Machine Learning** to classify ECG heartbeats as **Normal** or **Abnormal**. It covers the full pipeline: signal acquisition, noise filtering, frequency-domain analysis, feature extraction, model training, and evaluation.

---

## Dataset

- **Source:** [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) (via `wfdb`)
- **Sampling Rate:** 360 Hz
- **Records Used:** Up to 20 records for training/testing
- **Annotations:** Beat-level labels (`N` = Normal, others = Abnormal)

---

## Pipeline

```
Raw ECG Signal
      │
      ▼
Butterworth Bandpass Filter (0.5 – 40 Hz)
      │
      ▼
FFT / Frequency Analysis
      │
      ▼
Feature Extraction (RR Intervals + HRV)
      │
      ▼
ML Classification (Random Forest / XGBoost)
      │
      ▼
Evaluation (Accuracy, Confusion Matrix, Report)
```

---

## 🔧 DSP Techniques

### Butterworth Bandpass Filter
Removes baseline wander and high-frequency noise while preserving clinically relevant ECG components (0.5 – 40 Hz).

### FFT Analysis
Fast Fourier Transform is used to visualize and compare the frequency spectrum before and after filtering, confirming noise removal.

### R-Peak Detection
Peaks are detected on the squared filtered signal using `scipy.signal.find_peaks` with a minimum distance constraint.

---

## Features Extracted

| Feature | Description |
|---|---|
| `Current_RR` | Current RR interval (seconds) |
| `Mean_RR` | Mean of all RR intervals |
| `Std_RR` | Standard deviation (global HRV) |
| `Max_RR` | Maximum RR interval |
| `Min_RR` | Minimum RR interval |
| `Local_HRV` | Local HRV (±5 beat window) |
| `Instant_HR` | Instantaneous heart rate (BPM) |

---

##  Models

| Model | Description |
|---|---|
| **Random Forest** | 100 estimators, balanced class weights, max depth 12 |
| **XGBoost** | 100 estimators, learning rate 0.1, max depth 5 |

Both models are trained on an 80/20 train-test split with stratification.

---

##  Results

- Confusion matrices and classification reports are generated for both models
- Feature importance is plotted to identify which RR-based features contribute most
- A bar chart compares Random Forest vs. XGBoost accuracy side by side

---

## Project Structure

```
├── dspProject.ipynb     # Main notebook
├── 100.dat              # Example MIT-BIH record (raw signal)
├── 100.hea              # Header file
├── 100.atr              # Annotation file
└── README.md
```

---

## Team Contributions

- **Signal filtering & bandpass filter design** — Butterworth filter implementation and zero-phase filtering
- **FFT analysis** — Frequency domain visualization before and after filtering
- **Feature extraction** — RR interval and HRV feature engineering
- **Model training & evaluation** — Random Forest and XGBoost classification with metrics
- **Visualization** — Time-domain plots, confusion matrices, feature importance charts

