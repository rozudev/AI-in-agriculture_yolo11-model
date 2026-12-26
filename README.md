# Eggplant Crop Damage Detection Using YOLO11
### Computer Vision Model Development: From Initial Prototype to Final System

An AI-powered agricultural computer vision research project focused on detecting eggplant crop damage associated with Eggplant Fruit and Shoot Borer (EFSB) infestation using YOLO11, OpenCV, and Raspberry Pi 5.

This repository documents the development and experimentation of the computer vision models, beginning with the first prototype, progressing through comparative model experiments, and culminating in the final YOLO11n model intended for edge-AI deployment.

![image alt](https://github.com/rozudev/AI-in-agriculture_yolo11-model/blob/main/model%20results/final%20system%20model/val_batch0_labels.jpg?raw=true)

---

## Project Overview

This project explores the application of computer vision and deep learning in agriculture, specifically for detecting healthy eggplants and identifying visible signs of EFSB-related crop damage.

The project uses the YOLO11 object detection architecture to identify and localize eggplant conditions through images and video input.

The development process involved multiple iterations of dataset collection, annotation, augmentation, model training, performance evaluation, and software prototyping.

Three major development stages were conducted:

- **Prototype 1:** Initial binary object detection using YOLO11n.
- **Prototype 2:** More specific damage detection and comparison between YOLO11n and YOLO11s.
- **Final System Model:** Development of the final YOLO11n model, selected for its intended practical application in real-time agricultural monitoring and Raspberry Pi 5 edge-AI deployment.

The repository also contains functional software prototypes that allow users to test the trained models using video input and observe their detection outputs.

## Related Repository

This repository focuses on the development, training, evaluation, and comparison of the YOLO11 eggplant crop-damage detection models, from the initial prototype to the final trained model.

For the Raspberry Pi 5 deployment, real-time detection implementation, and complete system setup, visit the companion repository:

**[Crop Damage Detection – Raspberry Pi](https://github.com/rozudev/crop-damage-detection_raspberry-pi)**

This companion repository documents how the final YOLO11 model is integrated with Raspberry Pi 5 and OpenCV to create a functional crop-damage detection system.

## Project Goals

The primary goals of this project are:

1. Develop a computer vision model capable of detecting healthy eggplants and visible signs of EFSB-related damage.
2. Explore different YOLO11 model configurations and evaluate their detection performance.
3. Improve dataset coverage through additional image collection, annotation, and augmentation.
4. Compare model performance to support the selection of an appropriate architecture for the intended application.
5. Develop functional software prototypes that demonstrate detection using video input.
6. Integrate the selected model into a Raspberry Pi 5-based edge-AI system.
7. Explore the potential application of AI-assisted crop monitoring as a tool for agricultural use.

## Repository Contents

The repository is organized into the following files and directories:

| File / Directory | Description |
|---|---|
| `model results/` | Model evaluation results, including precision-recall curves, F1 curves, confusion matrices, and other performance visualizations. |
| `eggplant pictures test/` | Test images showing different eggplant conditions for experimenting with the trained models. |
| `eggplant demo-video/` | Demonstration videos used to observe the detection process. |
| `best1.pt` | Trained weights for Prototype 1. |
| `best2.1.pt` | Trained YOLO11s weights for Prototype 2.1. |
| `best2.2.pt` | Trained YOLO11n weights for Prototype 2.2. |
| `final.pt` | Trained weights for the Final System Model. |
| `prototype1_yolo11n_opencv.py` | Functional software prototype using the first YOLO11n model. |
| `prototype2.1_yolo11s_opencv.py` | Functional software prototype using the YOLO11s model. |
| `prototype2.2_yolo11n_opencv.py` | Functional software prototype using the YOLO11n model from Prototype 2. |
| `final-system_yolo11n_opencv.py` | Functional software prototype using the final YOLO11n model. |
| `requirements.txt` | Python dependencies required for running the software prototypes. |
| `README.md` | Project documentation and instructions. |

*The four Python scripts are functional software prototypes designed to demonstrate model inference and detection using video input. They are not simply training scripts.*

## Requirements and Technologies

### Software Requirements

- Python 3.11
- OpenCV
- Ultralytics YOLO
- NumPy
- A Python IDE or code editor (Visual Studio Code, PyCharm, Vim, or another compatible IDE)
- Git (optional, for cloning the repository)

### Development Tools

| Technology | Purpose |
|---|---|
| Python 3.11 | Primary programming language |
| YOLO11n | Lightweight object detection architecture |
| YOLO11s | Alternative model architecture for comparison |
| OpenCV | Video processing and detection visualization |
| Roboflow | Dataset management, annotation, and augmentation |
| Kaggle | Model training and experimentation |
| Raspberry Pi 5 | Edge-AI deployment platform |
| Vim | Development environment used during implementation |

### Hardware

- Computer or laptop for running the software prototypes.
- Webcam or compatible video input source.
- Raspberry Pi 5 for the edge-AI implementation.

**Note:** The Python video prototypes can be tested on a compatible computer. Raspberry Pi 5 is required for the separate edge-AI deployment setup, not for basic desktop testing.

---

## Installation and Setup

### Step 1: Clone the Repository

Open your terminal or IDE terminal and execute:

```bash
git clone https://github.com/rozuDev/AI-in-agriculture_yolo11-model.git
```

Navigate to the project directory:

```bash
cd AI-in-agriculture_yolo11-model
```

### Step 2: Create a Virtual Environment

For Windows:

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

For Linux:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

If you encounter dependency issues, verify that Python 3.11 is being used and that the installed packages are compatible with your system.

### Step 4: Open the Project in Your IDE

Open the cloned repository folder using your preferred IDE.

Make sure that the virtual environment is activated and selected as your Python interpreter.

### Step 5: Verify Model Files

Ensure that the following trained model weights are available in the repository:

- `best1.pt`
- `best2.1.pt`
- `best2.2.pt`
- `final.pt`

The Python scripts must reference the correct model file paths.

---

## Running the Functional Software Prototypes

The repository contains four functional software prototypes. Each script uses a different trained model to demonstrate eggplant detection through video input.

Before running a script, verify the video source or input configuration inside the corresponding Python file. Set it to the intended video file or supported camera source.

### Prototype 1 — Initial YOLO11n Model

Model: `best1.pt`

```bash
python prototype1_yolo11n_opencv.py
```

### Prototype 2.1 — YOLO11s Model

Model: `best2.1.pt`

```bash
python prototype2.1_yolo11s_opencv.py
```

### Prototype 2.2 — YOLO11n Model

Model: `best2.2.pt`

```bash
python prototype2.2_yolo11n_opencv.py
```

### Final System — YOLO11n Model

Model: `final.pt`

```bash
python final-system_yolo11n_opencv.py
```

### What to Expect

When a script is executed, the model processes the configured video input and performs object detection.

The output allows users to observe:

- Detected eggplant conditions.
- Predicted object classes.
- Detection bounding boxes.
- Model confidence scores.
- Detection results displayed through the OpenCV video window.

Press the appropriate exit key configured in the script to close the detection window.

**Important:** These scripts are demonstration prototypes. Their input configuration, display behavior, and execution requirements may differ. Refer to the individual Python files for their specific settings.

---

## Testing with Provided Images and Videos

This repository includes sample images and demonstration videos to help users examine the detection capabilities of the trained models.

### Eggplant Test Images

Directory: `eggplant pictures test/`

Contains images of different eggplant conditions.

Users can use these images to experiment with the trained weights and observe how the models identify the available detection classes.

### Eggplant Demonstration Videos

Directory: `eggplant demo-video/`

Contains two demonstration videos:

- `eggplant1.mp4`
- `eggplant2.mp4`

These videos allow users to observe the model's detection behavior using actual video footage rather than individual static images.

To test a video, configure its file path in the corresponding Python script before execution.

### Model Evaluation Results

Directory: `model results/`

Contains visualizations and evaluation outputs generated during model training and evaluation, including:

- Precision-Recall (PR) curves.
- F1-score curves.
- Confusion matrices.
- Training and validation results.
- Other model performance visualizations.

These materials provide additional information about the model's behavior and detection performance.

---

# Model Development and Experimental Progress

The computer vision model underwent three major development stages. Each stage involved changes in dataset size, detection classes, model configurations, and experimental objectives.

## Prototype 1 — Initial Binary Detection

**Model:** YOLO11n  
**Weights:** `best1.pt`

The first prototype established the initial object detection approach for identifying healthy and EFSB-infected eggplants.

Instead of identifying individual damage symptoms, this version used two detection classes:

- Healthy eggplant
- EFSB-infected eggplant

### Dataset Information

| Description | Quantity |
|---|---:|
| Original images | 305 |
| Total images after augmentation | 763 |
| Training images after augmentation | 687 |
| Validation images | 37 |
| Testing images | 39 |

**Dataset distribution:**

Before augmentation:
- Training: 229 images (76%)
- Validation: 37 images (12%)
- Testing: 39 images (12%)

After augmentation:
- Training: 687 images
- Validation: 37 images
- Testing: 39 images

Only the YOLO11n architecture was used during this initial experiment.

### Performance Results

| Metric | Result |
|---|---:|
| Validation precision | 0.673 |
| Validation recall | 0.612 |
| Overall mAP50 | 0.699 |
| Healthy mAP50 | 0.838 |
| EFSB mAP50 | 0.560 |
| mAP50–95 | 0.210 |
| Peak F1-score | 0.660 |
| F1 confidence threshold | 0.240 |
| Micro precision | 0.7931 |
| Micro recall | 0.7797 |
| Micro F1-score | 0.7863 |
| Background false positives | 9 |

### Development Objective

Establish an initial detection model and evaluate its ability to distinguish healthy eggplants from EFSB-infected eggplants.

The limitations of binary detection motivated the development of a more specific classification approach in the next prototype.

---

## Prototype 2 — Specific Damage Detection and Model Comparison

**Models:**
- Prototype 2.1: YOLO11s (`best2.1.pt`)
- Prototype 2.2: YOLO11n (`best2.2.pt`)

The second prototype introduced a more specific detection approach.

Instead of grouping all EFSB-related damage into a single category, the model was developed to identify individual visible conditions.

### Detection Classes

1. Healthy eggplant
2. Fruit borer
3. Fruit rot

### Dataset Information

| Description | Quantity |
|---|---:|
| Reported original images | 565 |
| Total images after augmentation | 1,469 |
| Training images after augmentation | 1,356 |
| Validation images | 57 |
| Testing images | 56 |

**Dataset distribution:**

Before augmentation:
- Training: 443 images (80%)
- Validation: 57 images (10%)
- Testing: 56 images (10%)

After augmentation:
- Training: 1,356 images
- Validation: 57 images
- Testing: 56 images

Two YOLO11 model configurations were trained to compare their detection performance:

- YOLO11s — Prototype 2.1
- YOLO11n — Prototype 2.2

### Prototype 2.1 — YOLO11s

Weights: `best2.1.pt`

| Metric | Result |
|---|---:|
| Validation precision | 0.655 |
| Validation recall | 0.433 |
| Crop-object precision | 0.8142 |
| Crop-object recall | 0.7319 |
| Full-matrix precision | 0.0256 |
| Overall mAP50 | 0.526 |
| Healthy mAP50 | 0.737 |
| Fruit rot mAP50 | 0.438 |
| Fruit borer mAP50 | 0.403 |
| mAP50–95 | 0.170 |
| Peak F1-score | 0.550 |
| F1 confidence threshold | 0.479 |
| Background false positives | 3,848 |

### Prototype 2.2 — YOLO11n

Weights: `best2.2.pt`

| Metric | Result |
|---|---:|
| Validation precision | 0.533 |
| Validation recall | 0.547 |
| Crop-object precision | 0.8361 |
| Crop-object recall | 0.7391 |
| Full-matrix precision | 0.0470 |
| Overall mAP50 | 0.529 |
| Fruit rot mAP50 | 0.409 |
| Fruit borer mAP50 | 0.369 |
| mAP50–95 | 0.160 |
| Peak F1-score | 0.560 |
| F1 confidence threshold | 0.373 |
| Background false positives | 2,050 |

### YOLO11s vs. YOLO11n Comparison

The comparison was conducted to examine the performance of two YOLO11 model configurations under the second prototype's three-class detection task.

| Metric | YOLO11s | YOLO11n |
|---|---:|---:|
| Overall mAP50 | 0.526 | 0.529 |
| Validation precision | 0.655 | 0.533 |
| Validation recall | 0.433 | 0.547 |
| Fruit rot mAP50 | 0.438 | 0.409 |
| Fruit borer mAP50 | 0.403 | 0.369 |
| mAP50–95 | 0.170 | 0.160 |
| Peak F1-score | 0.550 | 0.560 |
| Background false positives | 3,848 | 2,050 |

### Experimental Findings

The results showed that neither configuration consistently outperformed the other.

- YOLO11s achieved higher validation precision and higher mAP50 for fruit rot and fruit borer.
- YOLO11n achieved higher validation recall, overall mAP50, crop-object precision, crop-object recall, and peak F1-score.
- YOLO11n also produced fewer reported background false positives.

Although YOLO11s performed better on certain individual metrics, YOLO11n showed advantages in several other evaluation measurements.

These findings contributed to the decision to continue development using YOLO11n for the final system.

---

## Final System Model — YOLO11n

**Model:** YOLO11n  
**Weights:** `final.pt`

The final system model represents the most developed version of the computer vision model.

The decision to use YOLO11n was based on the comparative experiments conducted during Prototype 2, together with the intended application of the system on Raspberry Pi 5.

The final development stage focused on expanding the dataset and preparing the model for practical edge-AI integration.

### Detection Classes

1. Healthy eggplant
2. Fruit rot
3. Fruit borer

### Dataset Information

| Description | Quantity |
|---|---:|
| Original collected images | 2,510 |
| Reported total after augmentation | 6,527 |
| Training images before augmentation | 2,008 |
| Validation images | 251 |
| Testing images | 251 |
| Training images after augmentation | 6,024 |

**Dataset distribution:**

Before augmentation:
- Training: 2,008 images (80%)
- Validation: 251 images (10%)
- Testing: 251 images (10%)

After augmentation:
- Training: 6,024 images
- Validation: 251 images
- Testing: 251 images

### Final Model Performance

| Metric | Result |
|---|---:|
| Validation precision (last epoch) | 0.6264 |
| Validation recall (last epoch) | 0.499 |
| Overall mAP50 (PR curve) | 0.531 |
| mAP50 (last epoch) | 0.5067 |
| Healthy eggplant mAP50 | 0.759 |
| Fruit rot mAP50 | 0.497 |
| Fruit borer mAP50 | 0.336 |
| mAP50–95 (last epoch) | 0.2161 |
| Peak F1-score | 0.535 |
| F1 confidence threshold | 0.326 |

### Final Model Development Decision

YOLO11n was selected for the final system because of its comparatively favorable results in the second prototype and its suitability as a lightweight architecture for the intended Raspberry Pi 5 application.

The final model also incorporated a substantially expanded dataset compared with the previous development stages.

The final results showed:
- Higher fruit rot mAP50 compared with Prototype 2.2.
- Slightly higher overall mAP50 compared with Prototype 2.2.
- Lower fruit borer mAP50 compared with Prototype 2.2.
- A separately reported healthy eggplant mAP50 of 0.759.

The final model did not demonstrate uniform performance improvements across every metric. Nevertheless, the expanded dataset, more developed detection classes, and deployment-oriented implementation represent important stages in the project's development.

---

# Overall Model Comparison

The following table summarizes the reported evaluation results across all four model experiments.

| Metric | Prototype 1 | Prototype 2.1 | Prototype 2.2 | Final Model |
|---|---:|---:|---:|---:|
| Architecture | YOLO11n | YOLO11s | YOLO11n | YOLO11n |
| Number of classes | 2 | 3 | 3 | 3 |
| Overall mAP50 | 0.699 | 0.526 | 0.529 | 0.531 |
| Validation precision | 0.673 | 0.655 | 0.533 | 0.6264 |
| Validation recall | 0.612 | 0.433 | 0.547 | 0.499 |
| mAP50–95 | 0.210 | 0.170 | 0.160 | 0.2161* |
| Peak F1-score | 0.660 | 0.550 | 0.560 | 0.535 |

*Final model mAP50–95 is the last-epoch result, whereas the other listed values are reported according to their respective evaluation summaries.*

### Interpretation

Prototype 1 achieved the highest overall mAP50, but it used a different two-class detection task. Therefore, its results should not be directly interpreted as superior to the three-class models.

Among the three-class experiments, Prototype 2.1 achieved the highest fruit borer mAP50, while the final model achieved the highest fruit rot mAP50.

The final model achieved only a small increase in overall mAP50 compared with Prototype 2.2. Its results demonstrate that increasing dataset size does not automatically guarantee improvements across every detection category.

**Important evaluation consideration:** The comparisons represent reported experimental results. They should not be treated as perfectly controlled head-to-head comparisons unless the dataset composition, evaluation split, preprocessing, and evaluation settings are verified to be consistent.

---

# Dataset Development and External Resources

The project involved multiple stages of dataset collection, annotation, preparation, and training.

### Roboflow Datasets

The following Roboflow projects document the datasets used during model development:

1. Prototype 1 Dataset: [https://app.roboflow.com/rozudev-lab/1st-prototype-efsb-eggplant-detection/browse?queryText=&pageSize=100&startingIndex=0&browseQuery=true]
2. Prototype 2 Dataset: [https://app.roboflow.com/rozudev-lab/2nd-prototype-efsb-eggplant-detection/browse?queryText=&pageSize=100&startingIndex=0&browseQuery=true]
3. Final Model Dataset: [https://app.roboflow.com/rozudev-lab/efsb-infestation-detection-using-yolo11-final-stage-research/browse?queryText=&pageSize=100&startingIndex=0&browseQuery=true]

### Kaggle Training Notebooks

The following Kaggle notebooks contain the model training and experimentation workflows:

1. Prototype 1 Training: [https://www.kaggle.com/code/fatimaroseptorres/1st-prototype-efsb-eggplant-detection-yolo11n]
2. Prototype 2.1 Training (YOLO11s): [https://www.kaggle.com/code/fatimaroseptorres/2nd-prototype-efsb-detection-yolo11s]
3. Prototype 2.2 Training (YOLO11n): [https://www.kaggle.com/code/fatimaroseptorres/2nd-prototype-efsb-detection-yolo11n]
4. Final Model Training: [https://www.kaggle.com/code/fatimaroseptorres/final-system-efsb-detection-eggplant]

### YouTube Demonstrations

Video demonstrations showing the detection process and project outputs:

1. 1st Prototype Demonstration: [https://www.youtube.com/shorts/5SLFLQ5rwqI]
2. 2nd Prototype Demonstration: [https://www.youtube.com/shorts/l79TnnDsFk0]
3. Final System Demonstration: [https://www.youtube.com/shorts/RgWvafJLTpA]

---

# Research Contributions and Project Roles

This project was conducted as an eight-member school research group.

Although all members contributed to the overall research project through shared expenses, documentation, research worksheets, and other group responsibilities, the technical development of the computer vision system was primarily handled by one member.

### My Role: Technical Leader, Primary AI Developer, and Lead Researcher

**My Primary responsibilities and Contributions:**

- Led the development of the computer vision component.
- Designed and developed the YOLO11 object detection models independently.
- Designed the system architecture of the project.
- Managed the model development process using Roboflow and Kaggle.
- Personally collected the eggplant images used during Prototype 1 and Prototype 2.
- Participated in the final farm data collection alongside three other group members, contributing to the collection of more than 2,000 original images.
- Handled dataset annotation and preparation.
- Managed image augmentation and dataset organization.
- Conducted model training and experimentation.
- Developed and evaluated the YOLO11n and YOLO11s configurations.
- Analyzed model performance, including precision, recall, mAP, F1-score, and confusion matrices.
- Developed the four functional software prototypes using Python and OpenCV.
- Handled AI model integration and deployment on Raspberry Pi 5.
- Took primary responsibility for the technical research and contributed substantially to the research paper.

### Other Group Contributions

The other members contributed to the collaborative research process through:

- Shared financial contributions for project expenses and equipment.
- Research documentation and organization.
- Answering research worksheets and school requirements.
- Supporting project coordination and other research responsibilities.
- Participating in the final farm image collection, with three other members joining the manual collection.

The project was a collaborative research effort, with different members handling different responsibilities.

---

# Limitations and Future Development

Although the final model represents the most developed version of the project, several limitations remain.

### Current Limitations

- Detection performance varies across the three classes.
- Fruit borer detection remains an area requiring further improvement.
- Background false detections and classification errors require continued evaluation.
- Detection performance may vary depending on lighting, camera angle, image quality, and environmental conditions.
- The model requires additional testing under different real-world agricultural conditions.
- Reported evaluation metrics do not independently establish real-world field reliability.

### Future Improvements

Potential future development includes:

1. Expanding the dataset with more diverse eggplant conditions.
2. Improving the representation of underperforming detection classes.
3. Reviewing annotation consistency and dataset quality.
4. Experimenting with additional training configurations and hyperparameters.
5. Conducting more extensive field testing.
6. Evaluating inference speed and resource consumption on Raspberry Pi 5.
7. Exploring model optimization for edge-AI applications.
8. Improving detection reliability under different environmental conditions.

---

# Project Scope and Disclaimer

This repository documents the research, experimentation, and functional software prototyping of an AI-based eggplant crop damage detection system.

The model is intended as an experimental agricultural monitoring tool. Its predictions should not be treated as definitive diagnoses of crop conditions or as a replacement for professional agricultural assessment.

Detection performance depends on the training dataset, image conditions, model configuration, and deployment environment.

The repository is intended for educational, research, and development purposes.

---

# Acknowledgment

This project was developed as part of a collaborative agricultural research initiative involving eight student researchers.

Special recognition is given to the technical lead and primary AI developer for independently handling the computer vision model development pipeline, including initial dataset collection, annotation, model training, comparative experimentation, software prototyping, and Raspberry Pi 5 integration.

The contributions of all group members through research collaboration, financial support, documentation, and field data collection are also acknowledged.

---

# License

This repository is distributed under the MIT License, subject to the terms of the included `LICENSE` file.

Third-party datasets, external resources, and dependencies may have separate licensing and usage requirements. Users should review their respective terms before redistribution or commercial use.

---

**Developed as part of an AI in Agriculture research project.**

**Technologies:** Python · YOLO11 · OpenCV · Roboflow · Kaggle · Raspberry Pi 5 · Edge AI

**Repository:** `AI-in-agriculture_yolo11-model`
