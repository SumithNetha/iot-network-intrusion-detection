# IoT Network Intrusion Detection Using CNN

A web-based Intrusion Detection System (IDS) for IoT environments using Convolutional Neural Networks (CNN).

The project detects malicious and abnormal network traffic patterns and predicts intrusion categories through trained deep learning models.

---

## Project Overview

This project applies Deep Learning techniques to classify network traffic and identify intrusions in IoT environments.

The application uses:

* Flask for web interface
* TensorFlow / Keras for CNN model loading
* Scikit-learn for preprocessing
* Pandas and NumPy for dataset processing

---

# Features

* Intrusion Detection using CNN
* IoT Traffic Classification
* CSV Input Prediction
* Web Interface using Flask
* Data Preprocessing
* Multiple Trained Models
* Notebook-based Training Workflow

---

# Technology Stack

* Python
* Flask
* TensorFlow
* Keras
* NumPy
* Pandas
* Scikit-learn
* Jupyter Notebook

---

# Project Structure

```text
iot-network-intrusion-detection
│
├── app.py
├── requirements.txt
├── README.md
│
├── data
│   ├── Predicting
│   └── Training
│
├── models
│   ├── Binary CNN
│   ├── CNN1D
│   
│
├── notebook
│
└── templates
```

---

# Installation

Clone repository:

```bash
git clone https://github.com/SumithNetha/iot-network-intrusion-detection.git
```

Move into folder:

```bash
cd iot-network-intrusion-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run application:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

---

# Datasets

Dataset files are stored in:

```text
data/
```

Training and testing datasets are used for intrusion classification.

---

# Models

Pretrained CNN models are available inside:

```text
models/
```

Includes:

* Binary CNN
* CNN1D
* CNN2D
* CNN3D

---

# Future Improvements

* Real-time Packet Monitoring
* Dashboard Analytics
* Cloud Deployment
* Improved Detection Accuracy

---

