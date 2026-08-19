# Network Intrusion Detection Using Vanilla Transformers

A deep learning-based **Network Intrusion Detection System (NIDS)** that uses a Vanilla Transformer architecture with Multi-Head Self-Attention to identify malicious network traffic and classify different attack types.

## Overview

The project analyzes network-flow features and learns patterns associated with benign and malicious activities. The model uses self-attention to capture relationships between network traffic features and performs multi-class attack classification.

The dataset contains network traffic records representing normal activity and different attack categories. The preprocessing pipeline handles missing values, removes unnecessary attributes, encodes attack labels, and prepares the data for Transformer-based classification.

## Attack Categories

The implemented prediction pipeline supports:

* Benign / No Attack
* Botnet Attack
* Brute-Force Attack
* DoS Attack
* Infiltration Attack
* Portscan
* Other/Unknown traffic

## Model Architecture

The implemented model uses:

* Multi-Head Attention with 4 attention heads
* Layer Normalization
* Dropout
* Global Average Pooling
* Dense layers
* Softmax output layer

The core model is implemented using **TensorFlow/Keras**.

## Data Processing

The network traffic data is processed through:

1. Removing irrelevant network-flow columns
2. Handling missing numerical and categorical values
3. Mapping detailed attack labels into broader attack categories
4. Encoding categorical labels
5. Splitting data into training, validation, and testing sets
6. Reshaping the feature vectors for Transformer input

The project also evaluates the trained model using a **confusion matrix, Precision-Recall curve, ROC curve, accuracy and loss plots**.

## Streamlit Application

A Streamlit web interface is included for practical inference. Users can upload a network traffic dataset in **CSV or Excel format**, preview the processed data, run attack predictions, view predicted attack types, and download the results as a CSV file.

## Technologies

**Python · TensorFlow · Keras · Pandas · NumPy · Scikit-learn · Streamlit · Matplotlib · Seaborn · Network Security · Deep Learning · Transformers**

## Project Goal

The primary goal is to build an intelligent intrusion detection system capable of automatically identifying malicious network behavior and providing a practical interface for analyzing network traffic.
