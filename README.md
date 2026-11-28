# UR3 Protective Stop – TinyML

**Status:** in progress (step 1 of 4)

Predict when a UR3 collaborative robot arm triggers a protective stop, using joint sensor data, with a model small enough to run on a microcontroller. The question to test: does an INT8 model lose at most 2 F1 points compared with float32?

## Data

[UR3 CobotOps](https://doi.org/10.24432/C5J891) (UCI Machine Learning Repository, CC BY 4.0): joint currents, temperatures and speeds (J0–J5), tool current and operation cycle from a UR3.

- 7,409 rows, 240 operation cycles
- 54 rows with missing values (dropped)
- 278 protective stops = 3.8% of rows → a rare class, so the metrics are **F1 and recall for the stop class**, not accuracy

## Method

- Train/test split **by time** (first 80% / last 20%, no shuffling), so the model never learns from the future
- Step 1 baselines: logistic regression and random forest (float32, scikit-learn), with class weights for the rare class

## Plan

1. ✅ Explore the data + float32 baseline → [`notebooks/01_data_and_float32_baseline.ipynb`](notebooks/01_data_and_float32_baseline.ipynb)
2. ⏳ Small neural network (TensorFlow) + INT8 quantization (TFLite), F1 comparison
3. ⏳ Test on a simulated microcontroller (Wokwi)
4. ⏳ Write-up

## Results

Filled in from actual runs only.

| Step | Model | F1 (stop) | Recall (stop) |
|---|---|---|---|
| 1 | Logistic regression (float32) | – | – |
| 1 | Random forest (float32) | – | – |

## How to run

Open the notebook in Google Colab and run all cells. It downloads the dataset itself.

## Context

Project from the Vocaid DEEP program (TinyML / Physical AI).
