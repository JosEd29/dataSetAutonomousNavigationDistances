# dataSetAutonomousNavigationDistances
# Vision-Based Autonomous UAV Navigation Dataset (Sim2Real & YOLO11-cls)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Model: YOLO11n-cls](https://img.shields.io/badge/Model-YOLO11n--cls-blue)](https://github.com/ultralytics/ultralytics)

## 🇬🇧 English Description

This repository contains the dataset and the pre-trained weights used in the paper **"Vision-Based Autonomous UAV Navigation: A Sim2Real Approach Using Virtual Reality and YOLO11n-cls"** (COMIA 2026). 

Unlike traditional bounding-box detection datasets, this dataset is designed for **discrete spatial classification**. The images map a person's position into 12 specific spatial zones, allowing a drone to directly translate the predicted class into flight control commands (e.g., move forward, rotate left) without needing to calculate bounding box centroids.

### 🗂️ Dataset Structure: The 12 Spatial Classes
The workspace is divided into continuous spatial zones to simulate real-world drone dynamics.
* **4 Distances:**
  * `1m`: Range from 0.50m to 1.50m
  * `2m`: Range from 1.50m to 2.50m
  * `3m`: Range from 2.50m to 3.50m
  * `4m`: Range from 3.50m to 4.50m
* **3 Orientations:** `Left` (Izquierda), `Center` (Centro), `Right` (Derecha).

*(e.g., The class `1mCentro` contains images of a person standing between 0.5m and 1.5m directly in front of the drone).*

### 🧬 Data Augmentation (Sim2Real Gap Mitigation)
To close the Simulation-to-Reality gap and make the model invariant to clothing colors and drone vibrations, the original dataset (300 images per class) was augmented to **950 images per class** (11,400 images total) using:
1. **HSV Color Augmentation:** Shifting hue to synthetic colors (green, magenta, purple, pink, light blue).
2. **Geometric Perturbation:** Random rotations ($\pm10^\circ$) and translations ($\pm10$ pixels) to simulate drone pitch and roll.

