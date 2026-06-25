Micro-Doppler Drone vs Bird Classification using Radar and YOLO Visual Confirmation

 Overview

The increasing use of drones in surveillance, delivery services, and commercial applications has created a need for reliable drone detection systems. Traditional radar systems often struggle to distinguish drones from birds because both appear as small airborne objects.

This project presents an intelligent classification system that combines Micro-Doppler radar signatures with computer vision techniques to accurately differentiate drones from birds. The system utilizes radar signal processing, deep learning, and object detection techniques to improve classification accuracy and reduce false alarms.



 Problem Statement

Radar systems can detect airborne targets but often cannot accurately distinguish drones from birds. This may result in false detections and security risks.

The objective of this project is to develop a robust classification framework that uses:

- Micro-Doppler radar signatures
- Time-frequency spectrogram analysis
- CNN-based classification
- YOLOv11 visual confirmation
- Decision-level fusion

to accurately identify whether the detected object is a drone or a bird.

---

Objectives

- Detect airborne targets using radar signals.
- Extract Micro-Doppler signatures from radar returns.
- Generate spectrograms using Short-Time Fourier Transform (STFT).
- Train a CNN model for drone and bird classification.
- Perform visual confirmation using YOLOv11.
- Fuse radar and vision results for improved reliability.
- Reduce false alarms and improve surveillance accuracy.



System Architecture

Radar Signal
        |
        V
      STFT
        |
        V
   Spectrogram
        |
        V
       CNN
        |
        V
 Drone/Bird Prediction
        |
        |
Camera Feed
        |
        V
     YOLOv11
        |
        V
 Object Detection
        |
        V
 Decision-Level Fusion
        |
        V
 Final Classification



Methodology

1. Radar Signal Acquisition

Radar captures reflected signals from airborne targets such as drones and birds.

 2. Micro-Doppler Extraction

Micro-Doppler signatures are extracted from radar signals.

Examples:

- Drone: Propeller blade rotations produce periodic frequency modulations.
- Bird: Wing flapping generates different Doppler patterns.

3. Time-Frequency Analysis

Short-Time Fourier Transform (STFT) is applied to convert radar signals into spectrogram images.

 4. CNN-Based Classification

The spectrogram images are provided as input to a Convolutional Neural Network (CNN) for classification.

Output Classes:

- Drone
- Bird

 5. YOLOv11 Visual Confirmation

A camera captures real-time images of the target.

YOLOv11 performs:

- Object Detection
- Bounding Box Generation
- Class Prediction

 6. Decision-Level Fusion

Radar classification results and YOLO detection results are combined to generate the final prediction.

---

 Technologies Used

 Programming Language

- Python

Deep Learning

- TensorFlow
- Keras
- PyTorch

 Computer Vision

- OpenCV
- YOLOv11

 Signal Processing

- NumPy
- SciPy
- STFT

 Data Visualization

- Matplotlib
- Seaborn

---

 Dataset

The project uses:

- Radar Micro-Doppler Dataset
- Drone Radar Signatures
- Bird Radar Signatures
- Image Dataset for YOLO Training

Dataset contains:

- Drone samples
- Bird samples
- Radar signals
- Spectrogram images

---

 Performance Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

 Accuracy Formula

Accuracy = (TP + TN) / (TP + TN + FP + FN)

---

 Advantages

- High classification accuracy.
- Reduced false alarms.
- Real-time surveillance capability.
- Improved drone detection reliability.
- Combines radar and vision information.



 Limitations

- Performance may decrease in severe weather conditions.
- Radar noise can affect classification accuracy.
- Requires sufficient training data.
- Small targets at long distances may be difficult to detect.

---

 Applications

- Border Security
- Military Surveillance
- Airport Monitoring
- Critical Infrastructure Protection
- Smart City Security
- Unauthorized Drone Detection



Future Scope

- Hybrid CNN-LSTM architecture.
- Transformer-based classification.
- Multi-radar fusion.
- Edge AI deployment.
- Real-time embedded implementation.
- Multi-class aerial object classification.



Results

The proposed system successfully differentiates drones and birds using Micro-Doppler signatures and YOLO-based visual confirmation. The fusion of radar and camera information improves overall classification performance and reliability.



Authors

Department of Computer Engineering

Micro-Doppler Drone vs Bird Classification using Radar and YOLO Visual Confirmation

Academic Project
