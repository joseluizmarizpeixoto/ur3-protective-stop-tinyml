# UR3 Protective Stop – TinyML

**Status:** in progress

Predict when a UR3 collaborative robot arm is about to trigger a protective stop or lose its grip, using sensor data, with a model small enough to run on a microcontroller.

## Data

UCI CobotOps: joint current, temperature and speed time series from a UR3.

## Plan

1. Explore the data
2. Baseline model and F1 score
3. Compact model and INT8 quantization
4. Test on a simulated microcontroller

## Context

Project from the Vocaid DEEP program (TinyML / Physical AI).
