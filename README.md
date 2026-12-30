# AISA – AI-Based Landmine Detection System

An AI-powered landmine detection research project using Deep Learning and Computer Vision to classify images into mine-related and free-zone categories.

## Project Overview

The project explores automated image-based landmine detection using Convolutional Neural Networks (CNN) and ResNet18 architectures.

It includes image preprocessing, dataset analysis, model training, model evaluation and a Flask-based web interface.

## Key Features

- RGB and thermal image processing.
- CNN-based image classification.
- ResNet18-based deep learning model.
- Image preprocessing and dataset validation.
- Flask web application for image uploads.
- Model training and evaluation pipeline.


## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Flask Web Application]
    B --> C[Upload Image]
    C --> D[Image Validation]
    D --> E[Image Preprocessing]
    E --> F[ResNet18 Model]
    F --> G[Image Classification]
    G --> H[Prediction and Confidence]
    H --> I[Results Dashboard]

    J[Landmine Dataset] --> K[Dataset Analysis]
    K --> L[Training and Validation]
    L --> M[Trained Deep Learning Models]
    M --> F

    N[Labelled Test Dataset] --> O[Model Evaluation]
    M --> O
    O --> P[Accuracy, Precision, Recall and F1-Score]
```

## Classification Categories

| Class | Description |
|---|---|
| free_zone | Images classified as free-zone |
| mine_related | Images classified as mine-related |

## Models

| Model | File |
|---|---|
| ResNet18 | resnet18_landmine_balanced.pth |
| RGB CNN | rgb_cnn_model.pth |
| Thermal CNN | thermal_cnn_model.pth |

## Technologies Used

- Python
- PyTorch
- CNN
- ResNet18
- OpenCV / Image Processing
- Flask
- HTML, CSS and JavaScript
- Pandas

## Project Structure

```text
AISA-Landmine-Detection/
│
├── DatainBrief_dataset_1/
│   ├── models/
│   ├── results/
│   └── src/
│
├── Landmine_detection/
│   ├── static/
│   │   ├── script.js
│   │   ├── style.css
│   │   └── uploads/
│   ├── templates/
│   │   └── index.html
│   ├── app.py
│   ├── aisa_app_updated.py
│   └── requirements.txt
│
└── .gitignore
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/shubhampp070-byte/AISA-Landmine-Detection.git
```

2. Navigate into the project:

```bash
cd AISA-Landmine-Detection
```

3. Create a virtual environment:

```bash
python -m venv .venv
```

4. Activate it on Windows:

```bash
.venv\Scripts\activate
```

5. Install dependencies:

```bash
pip install -r Landmine_detection/requirements.txt
```

Additional dependencies required by the training and inference scripts should be installed according to their imports.

6. Run the Flask application using the verified application entry point.

## Model Evaluation

The project includes dataset analysis, preprocessing and model evaluation scripts.

Evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

*Insert verified final evaluation results here.*

## Future Scope

- Improve classification performance.
- Explore advanced deep learning architectures.
- Optimize models for real-time inference.
- Improve deployment and visualization.
- Extend evaluation using diverse datasets.

## Disclaimer

This is an academic research prototype. Its predictions are not validated for operational landmine clearance or field safety. It must not be used as a substitute for certified mine-detection equipment or trained professionals.

## Application Screenshots

### 1. Homepage
![Homepage](screenshots/homepage.png)

### 2. Image Analysis
![Image Analysis](screenshots/image_analysis.png)

### 3. Detection Results
![Detection Results](screenshots/detection_results.png)

### 4. Model Performance
![Model Performance](screenshots/model_performance.png)

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shubhampp070-byte/AISA-Landmine-Detection.git
cd AISA-Landmine-Detection
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows:**

```powershell
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r Landmine_detection/requirements.txt
```

### 5. Run the application

```bash
cd Landmine_detection
python app.py
```

### 6. Open in browser

```text
http://127.0.0.1:5000
```

**Note:** Ensure the trained model files and their expected paths are available before running predictions.

## Author

**Shubham Patil**

GitHub: [@shubhampp070-byte](https://github.com/shubhampp070-byte)

---

If you find this project interesting, consider giving the repository a star!