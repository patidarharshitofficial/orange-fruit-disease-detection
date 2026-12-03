<div align="center">

# 🍊 Orange Fruit Disease Detection

**Deep learning for citrus disease image classification**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Model](https://img.shields.io/badge/Model-EfficientNet--B0-228B22?style=flat-square)

</div>

## Overview

An educational computer vision project that explores AI-assisted identification of orange fruit diseases using image classification. It combines an orange-versus-non-orange input gate with an EfficientNet-B0 classifier and a Streamlit interface.

The objective is to demonstrate a practical machine learning workflow, from model training and evaluation to interactive inference and visual explanations.

## Key Features

- Image upload and interactive predictions through Streamlit
- Input gate for orange-versus-non-orange detection, with manual override
- Five-class classification with confidence scores
- Grad-CAM heatmaps for visual interpretation of predictions
- Training, fine-tuning and evaluation scripts
- Additional multilingual and treatment-report application variants

## Supported Classes

| Class | Category |
| --- | --- |
| Black Spot | Disease |
| Canker | Disease |
| Greening | Disease |
| Healthy | Healthy fruit |
| Melanose | Disease |

## How It Works

```mermaid
flowchart TD
    A[Upload fruit image] --> B[Orange input gate]
    B --> C{Accepted or manually overridden?}
    C -->|No| D[Input warning]
    C -->|Yes| E[Prepare 224 x 224 image]
    E --> F[EfficientNet-B0 classifier]
    F --> G[Class prediction and confidence]
    F --> H[Grad-CAM visualization]
```

## Reported Model Evaluation

| Model | Validation accuracy | Test accuracy |
| --- | ---: | ---: |
| Original classifier | Not reported here | 95.96% (95/99) |
| Augmented experimental classifier | 95.60% (87/91) | 95.96% (95/99) |

These are previously recorded project results, not independently reproduced benchmarks. The test set contains only 99 images. The augmented experiment improved validation accuracy according to the original project documentation but did not improve overall test accuracy.

## Technology Stack

| Component | Technology |
| --- | --- |
| Programming | Python |
| Deep learning | TensorFlow / Keras, EfficientNet-B0 |
| Web interface | Streamlit |
| Image processing | Pillow, NumPy |
| Visualization | Matplotlib, Grad-CAM |
| Evaluation | scikit-learn |
| Configuration | YAML |

## Getting Started

Clone the repository (repository access is required while it is private):

```bash
git clone https://github.com/patidarharshitofficial/orange-fruit-disease-detection.git
cd orange-fruit-disease-detection
```

Create an isolated Python environment and activate it.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Use a Python version compatible with the pinned dependencies in [requirements.txt](requirements.txt).

Start the original application:

```bash
streamlit run app.py
```

Open http://localhost:8501 in your browser.

Alternative application entry points:

```bash
streamlit run app_multilingual.py
streamlit run app_treatment_report.py
```

Run one application at a time, or configure separate ports.

## Selected Project Files

| Path | Purpose |
| --- | --- |
| [app.py](app.py) | Original Streamlit inference application |
| [app_multilingual.py](app_multilingual.py) | Multilingual application variant |
| [app_treatment_report.py](app_treatment_report.py) | Treatment-report application variant |
| [config.yaml](config.yaml) | Training and model configuration |
| [requirements.txt](requirements.txt) | Python dependencies |
| models/ | Model artifacts and class metadata |
| [.gitignore](.gitignore) | Local files and publication exclusions |

The original app expects the following model assets under `models/`:

- `orange_disease_efficientnet_b0_final.keras`
- `class_names.json`
- `orange_gate_final.keras`
- `orange_gate_threshold.json`

## Dataset and Reproducibility

Large datasets, extracted images, local environments and most generated reports are excluded from Git. Training scripts require datasets in their expected local folders. Selected experimental reports may be tracked separately.

The configuration specifies 224 × 224 image inputs, a batch size of 32, a random seed of 42, and intended training/validation/test fractions of 70%/15%/15%. These settings describe the configuration, not a guarantee of the actual split used for every experiment.

## Limitations

- The input gate has accepted an apple-like fruit and rejected some genuine orange images in testing.
- Results are preliminary because of the small test set.
- Confidence scores and Grad-CAM heatmaps do not establish a reliable real-world diagnosis.
- This is an educational prototype, not a validated agricultural diagnostic system.

## Future Improvements

- Evaluate on a larger, independently collected test set.
- Improve robustness of orange-versus-non-orange detection.
- Document dataset provenance and reproducible training commands.
- Add verified application screenshots and broader deployment testing.

---

Project repository maintained at [patidarharshitofficial](https://github.com/patidarharshitofficial).
