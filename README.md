# Stampede Detection and Early Warning System

## Overview

The Stampede Detection and Early Warning System is an AI-powered crowd monitoring solution designed to analyze CCTV footage, estimate crowd density, monitor crowd movement patterns, and generate early warnings before dangerous crowd situations escalate into stampedes.

The system combines deep learning-based crowd density estimation with crowd motion analysis to identify abnormal crowd behavior and provide real-time risk assessment.

## Features

* Crowd density estimation using CSRNet
* Crowd movement analysis using Optical Flow
* Early warning generation for potential stampede situations
* Risk score calculation and monitoring
* Detection of abnormal crowd behavior
* Video upload and CCTV feed support
* Automated alert generation
* Historical risk trend visualization

## System Architecture

### Crowd Density Estimation

The system uses CSRNet (Congested Scene Recognition Network) to estimate the number of people present in a scene and generate density maps from CCTV footage.

### Motion Analysis

Optical Flow techniques are used to analyze crowd movement patterns, direction changes, and movement intensity.

### Risk Assessment

The system combines density and motion-based features to calculate a crowd risk score. Based on the calculated score, the crowd is classified into different risk categories.

### Alert Generation

When risk levels exceed predefined thresholds, the system generates warnings and alerts to notify operators of potential stampede situations.

## Technologies Used

### Backend

* Python
* OpenCV
* NumPy
* Scikit-learn
* PyTorch
* CSRNet

### Frontend

* HTML
* CSS
* JavaScript

### Machine Learning

* CSRNet for crowd density estimation
* Optical Flow for crowd motion analysis
* Classification models for risk prediction

## Required Model Files

The following pretrained model files are not included in this repository because they exceed GitHub's file size limits:

* csrnet_shanghaitech_partB.pth
* yolov8l.pt
* yolov8x.pt

Download these files separately and place them inside:

```text
crowd_detection/
```

Example:

```text
crowd_detection/
├── csrnet_shanghaitech_partB.pth
├── yolov8l.pt
├── yolov8x.pt
```


## Applications

* Crowd monitoring in public events
* Stadium safety management
* Railway station crowd control
* Airport crowd monitoring
* Festival and pilgrimage management
* Smart city surveillance systems

