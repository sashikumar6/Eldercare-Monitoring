# AI-Powered Elder Care Monitoring System

A deep learning–based video monitoring system for eldercare that recognizes daily activities and detects critical events such as **falls** and **waving for help**, triggering **automatic email alerts** for caregivers.

## What It Does
- Classifies human activities from video clips  
- Detects safety-critical events (falling, distress gestures)  
- Sends automated email notifications for timely intervention  

## Model
- **ResNet-18 (pretrained)** for spatial feature extraction  
- **LSTM** for temporal sequence modeling  
- Final classification across 5 activities:
  - Drinking, Eating, Walking, Waving, Falling

## Data
- **HMDB51** (selected daily activities)
- **Multiple Cameras Fall Dataset**
- Fixed-length video clips (30 frames), resized to 224×224

## Training
- 70 / 15 / 15 train-validation-test split  
- Loss: Cross-Entropy  
- Optimizer: Adam  

## Results
- **Test Accuracy:** 79.04%  
- **Test Loss:** 0.64  
- Demonstrates strong generalization for real-world scenarios

## Alert System
- Detects **falling** or **waving**
- Sends automated email alerts using SMTP
- Enables fast caregiver response

## Tech Stack
Python · PyTorch · Torchvision · OpenCV · SMTP

## Future Work
- Add more activity classes
- Deploy on edge devices for real-time inference
- Improve anomaly and distress detection
