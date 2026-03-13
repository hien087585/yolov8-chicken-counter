# YOLOv8 Chicken Counter

## Overview

This project implements a **chicken detection and counting system** using YOLOv8.
The model detects chickens in images and counts the number of detected instances using object detection.

The purpose of this project is to experiment with **computer vision techniques for poultry monitoring**.

---

## System Pipeline

The system follows the pipeline below:

Dataset Images → Preprocessing → YOLOv8 Detection & Counting → Output Visualization & Analysis

Steps:

1. Collect and annotate chicken images
2. Train YOLOv8 model
3. Detect chickens in test images
4. Draw bounding boxes with confidence scores
5. Count detected chickens

---

## Dataset

The dataset used in this project was annotated using **Roboflow** and contains approximately **6000 images** of chickens.

Dataset information:

* Total images: ~6000
* Classes: 1 (chicken)
* Annotation type: Bounding boxes
* Format: YOLO

Each chicken in the images was manually labeled with bounding boxes.

Some images in the dataset may contain **labeling errors or low-quality samples**, so filtering and cleaning the dataset may be necessary before training.

### Download Dataset

The dataset can be downloaded using the following command:

```bash
curl -L "https://app.roboflow.com/ds/DX47BjSyFA?key=qmu0cCw3OI" > roboflow.zip
unzip roboflow.zip
rm roboflow.zip
```

### Dataset Storage

The notebook in this repository loads the dataset from **Google Drive**.

Therefore, after downloading the dataset, you should upload it to your **own Google Drive** before running the notebook.

### Important Note

If you download the dataset directly from **Roboflow** or any other platform, you may need to **modify the dataset path in the notebook**.

The current code assumes the dataset directory is located in **Google Drive**, so incorrect paths may cause errors such as:

FileNotFoundError or dataset loading failures.

It is recommended to manage and clean the dataset directly on **Roboflow**, since it provides convenient tools for:

* Bounding box annotation
* Dataset filtering
* Dataset versioning
* Exporting datasets in YOLO format

---

## Recommended Environment

This project is recommended to run on **Google Colab**.

Steps:

1. Upload `count_chicken.ipynb` to your own Google Drive
2. Open the notebook using Google Colab
3. Mount your Google Drive
4. Run all cells to perform chicken detection and counting

Running on Colab ensures that the required dependencies and GPU acceleration are available.

---

## Environment Notes

Before running the project, please ensure that your **Python version and library dependencies are compatible**.

Recommended environment:

* Python version: **Python 3.9 – 3.10**

Required libraries:

* ultralytics
* opencv-python
* numpy
* matplotlib
* torch

Some libraries may not be supported in certain Python environments, so version compatibility should be checked if installation errors occur.

---

## Usage

Run the notebook:

count_chicken.ipynb

The notebook performs:

* loading YOLOv8 model
* detecting chickens in images
* drawing bounding boxes
* counting detected chickens

---

## Example Result

Example output of the detection system:

* Image size: 640 × 640
* Detected chickens: 12
* Inference time: ~16 ms per image

The model draws bounding boxes around chickens and displays confidence scores.

---

## Project Structure

yolov8-chicken-counter

count_chicken.ipynb
README.md
results/
requirements.txt

---

## Technologies

* Python
* YOLOv8
* OpenCV
* PyTorch
* Roboflow
* Google Colab

---

## Author

Vu Thi Thu Hien
