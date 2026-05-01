# Pothole and Garbage Detection using YOLO Models

This project focuses on detecting potholes and garbage from images and videos using deep learning-based object detection techniques. A comparative analysis of multiple YOLO models has been performed to evaluate their performance on a custom dataset.

## 🔍 Project Overview

* Detects potholes and garbage using object detection
* Implements and compares YOLOv8n, YOLO11n, and YOLO26n
* Evaluates models using standard metrics

## 📊 Dataset

* 13,000+ images
* Sources: Kaggle, Roboflow, and real-world data
* Preprocessing:

  * Removed corrupted images
  * Resized images to 640x640
  * Applied basic data augmentation
* Split: 70% Training, 20% Validation, 10% Testing

## ⚙️ Models Used

* YOLOv8n
* YOLO11n
* YOLO26n

## 📈 Performance Metrics

* Precision
* Recall
* F1-score
* mAP (Mean Average Precision)

## 🧪 Experiments

* Models trained for 50 and 100 epochs
* Tested on both images and video input

## 🏆 Results

* YOLO26n achieved the best overall performance
* Strong detection for potholes
* Some confusion observed between potholes and garbage due to visual similarity

## 🚀 Features

* Real-time object detection
* Multi-model comparison
* Works on images and video input

## 🔮 Future Scope

* Real-time deployment
* Mobile application integration
* Improved dataset diversity

## 🛠️ Tech Stack

* Python
* PyTorch
* Ultralytics YOLO
* OpenCV

## 👥 Team

* Himanshu Negi
* Sarang Negi
* Atul Negi
