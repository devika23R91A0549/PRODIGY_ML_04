# Hand Gesture Recognition using Data Visualization

## Project Overview

This project focuses on analyzing and visualizing a hand gesture recognition dataset to understand gesture distributions, subject contributions, and image characteristics. The project uses various visualization techniques to explore the dataset and prepare it for machine learning-based gesture recognition systems.

Hand gesture recognition plays an important role in Human-Computer Interaction (HCI), enabling intuitive control systems for applications such as virtual reality, robotics, gaming, and smart devices.

---

## Dataset

This project uses the **LeapGestRecog Hand Gesture Dataset**.

Dataset Link: https://www.kaggle.com/gti-upm/leapgestrecog

### Dataset Information

* Total Images: ~20,000
* Total Subjects: 10
* Gesture Classes: 10
* Image Type: Grayscale
* Image Format: PNG

### Gesture Classes

The dataset contains the following gesture categories:

1. 01_palm – Open Palm
2. 02_l – L Gesture
3. 03_fist – Closed Fist
4. 04_fist_moved – Moving Fist
5. 05_thumb – Thumb Gesture
6. 06_index – Index Finger
7. 07_ok – OK Gesture
8. 08_palm_moved – Moving Palm
9. 09_c – C Gesture
10. 10_down – Down Gesture

---

## Dataset Structure

```
leapGestRecog/
│
├── 00/
│   ├── 01_palm/
│   ├── 02_l/
│   ├── 03_fist/
│   ├── 04_fist_moved/
│   ├── 05_thumb/
│   ├── 06_index/
│   ├── 07_ok/
│   ├── 08_palm_moved/
│   ├── 09_c/
│   └── 10_down/
│
├── 01/
├── 02/
├── 03/
├── 04/
├── 05/
├── 06/
├── 07/
├── 08/
└── 09/
```

Each subject contains images of all gesture classes.

---

## Technologies Used

* Python
* OpenCV
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Data Visualization Techniques Used

The project includes multiple visualization techniques such as:

* Gesture distribution bar charts
* Pie charts for gesture percentage
* Subject-wise image distribution
* Heatmaps for gesture distribution
* Pixel intensity histograms
* Box plots for image count variation
* Scatter plots
* Line charts for gesture trends
* Correlation heatmaps
* Cumulative gesture graphs

These visualizations help understand the dataset structure before applying machine learning models.

---

## Project Workflow

1. Dataset Collection
2. Data Exploration
3. Dataset Statistics Calculation
4. Data Visualization using Charts
5. Gesture Distribution Analysis
6. Dataset Insights Generation

---

## Example Visualizations

The project generates visualizations such as:

* Gesture Distribution Chart
* Gesture Heatmap
* Subject Contribution Pie Chart
* Pixel Intensity Histogram
* Gesture Correlation Heatmap

These charts help identify patterns in the gesture dataset.

---

## Applications

Hand gesture recognition systems can be used in:

* Virtual Reality (VR)
* Augmented Reality (AR)
* Smart Home Control
* Gaming Interfaces
* Robotics
* Touchless Computer Interaction

---

