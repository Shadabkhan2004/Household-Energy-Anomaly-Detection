# Household Energy Anomaly Detection

This project detects unusual energy consumption patterns in household electricity data using a **deep learning LSTM autoencoder**.

## Project Overview

- **Objective:** Identify anomalies in energy usage to help households or utilities detect unusual consumption patterns (e.g., faulty appliances or abnormal behavior).  
- **Dataset:** UCI Household Power Consumption or similar smart meter datasets.  
- **Method:** 
  - LSTM autoencoder trained on hourly energy consumption sequences  
  - Reconstruction error used to flag anomalies  
  - Features include time-of-day (`sin_hour`, `cos_hour`) and rolling statistics  

## Features

- Data cleaning and preprocessing (handling missing values, negative readings)  
- Feature engineering for time-series patterns  
- LSTM model for sequence reconstruction  
- Anomaly detection with thresholding  
- Visualization of detected anomalies   

## Usage

1. Clone the repository:

```bash
git clone https://github.com/Shadabkhan2004/Household-Energy-Anomaly-Detection.git
cd household_energy_anomaly

```

## Install Dependencies

pip install -r requirements.txt


## Run

Open the notebook in Jupyter:

```bash
jupyter notebook hpc.ipynb

```