# 🧠 Cloud-Based Alzheimer's Disease Detection from MRI

A cloud-deployed deep learning system that classifies brain MRI scans into Alzheimer's disease stages using a Convolutional Neural Network, served through an interactive Streamlit web application.

Built as a Cloud Computing course project (Nirma University), covering the full pipeline: data preprocessing → CNN model training/evaluation → web app integration → cloud deployment.

## 🎯 What It Does

Users upload an MRI image (and optional patient details), and the app returns:
- The **predicted Alzheimer's stage**
- A **confidence score** for the top prediction
- A **bar chart** of prediction probabilities across all classes
- A **detailed, per-class probability breakdown**

## 🖥️ Demo

> Add your deployed Streamlit Cloud link here:
> `🔗 Live App: https://<your-app-name>.streamlit.app`

## 🗂️ Classes

| Class | Description |
|---|---|
| `NonDemented` | No signs of dementia |
| `VeryMildDemented` | Earliest detectable stage |
| `MildDemented` | Moderate progression |
| `ModerateDemented` | Advanced stage |

**Dataset:** Derived from the [Alzheimer's Multiclass MRI Dataset (Kaggle)](https://www.kaggle.com/datasets/aryansinghal10/alzheimers-multiclass-dataset-equal-and-augmented), pre-split into train/val/test — **4,316 images total** — and included in this repo under `data/` (see below).

## 🖼️ Example Images

| Non-Demented | Very Mild Demented |
|:---:|:---:|
| ![Non-Demented sample](docs/samples/non_demented.jpg) | ![Very Mild Demented sample](docs/samples/very_mild_demented.jpg) |

| Mild Demented | Moderate Demented |
|:---:|:---:|
| ![Mild Demented sample](docs/samples/mild_demented.jpg) | ![Moderate Demented sample](docs/samples/moderate_demented.jpg) |

*Actual sample MRI scans from the dataset, one per class.*

## 🗃️ Dataset

The full, pre-split dataset is included in this repo under `data/`, organized by split and class:

```
data/
├── train/                 # 3,008 images
│   ├── MildDemented/          756
│   ├── ModerateDemented/      754
│   ├── NonDemented/           751
│   └── VeryMildDemented/      751
├── val/                    # 642 images
│   ├── MildDemented/          162
│   ├── ModerateDemented/      162
│   ├── NonDemented/           161
│   └── VeryMildDemented/      161
└── test/                   # 650 images
    ├── MildDemented/          164
    ├── ModerateDemented/      164
    ├── NonDemented/           163
    └── VeryMildDemented/      163
```

Total: 4,316 images (~47 MB), well within GitHub's per-file and repo-size limits — no Git LFS required.

> **Attribution:** Sourced from the [Alzheimer's Multiclass MRI Dataset](https://www.kaggle.com/datasets/aryansinghal10/alzheimers-multiclass-dataset-equal-and-augmented) on Kaggle, split into train/val/test for this project. Included here for reproducibility of this specific project's training/evaluation split.
>
> The deployed app itself doesn't need `data/` at runtime — it only needs `model_clean.h5`. The dataset here is for anyone who wants to reproduce training or explore the data.

## 🏗️ How It Works

```
User uploads MRI (JPG/PNG)
   → Image resized to 128×128 & normalized
   → Model lazily loaded on first prediction (cached in session state)
   → CNN (Keras .h5 model) runs inference
   → Softmax output → predicted class + confidence
   → Results rendered in Streamlit (chart + probabilities)
```

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10 |
| Deep Learning | TensorFlow-CPU 2.13.0, Keras 2.13.1 |
| Data Processing | NumPy, Pandas, OpenCV |
| Visualization | Matplotlib, Seaborn |
| Web Framework | Streamlit |
| Deployment | Streamlit Cloud |
| Version Control | GitHub |

Dependency and runtime versions are pinned to keep the deployed environment reproducible.

## 📊 Model Development & Evaluation

- **Architecture:** CNN (Conv/Pool/Dense layers, softmax output), with an optional transfer-learning variant (MobileNet/ResNet/EfficientNet backbone)
- **Training:** categorical cross-entropy loss, Adam optimizer, early stopping & checkpointing
- **Evaluation metrics:** Accuracy, Loss, Precision, Recall, F1-score, Confusion Matrix
- Validation accuracy tracked training accuracy closely, indicating good generalization; the confusion matrix highlighted common confusions (e.g., Mild vs. Very Mild Demented)

Full write-up: [`docs/project-report.md`](docs/project-report.md)

## 📁 Project Structure

```
alzheimers-mri-detector/
├── app.py                   # Streamlit application (main entry point)
├── model_clean.h5           # Trained CNN model (inference-ready, compile=False)
├── requirements.txt         # Pinned Python dependencies
├── runtime.txt              # Pinned Python version (3.10) for deployment
├── data/                    # Full train/val/test dataset (4,316 images)
│   ├── train/
│   ├── val/
│   └── test/
├── docs/
│   ├── project-report.md    # Full project report (background, methodology, results)
│   └── samples/             # 4 example MRI images (1 per class) used in this README
│       ├── non_demented.jpg
│       ├── very_mild_demented.jpg
│       ├── mild_demented.jpg
│       └── moderate_demented.jpg
├── README.md
└── .gitignore
```

## 🚀 Run Locally

```bash
git clone https://github.com/TanviMadani/alzheimers-mri-detector.git
cd alzheimers-mri-detector
pip install -r requirements.txt
streamlit run app.py
```

App opens at `http://localhost:8501`.

## ☁️ Deploy on Streamlit Cloud

1. Push this repo to GitHub (structure above)
2. Go to [share.streamlit.io](https://share.streamlit.io) and connect your GitHub account
3. Select the repo, set `app.py` as the entry point
4. Deploy — Streamlit Cloud installs from `requirements.txt`, respects `runtime.txt`, and gives you a public URL

> **Deployment note:** An earlier model export (`.keras` format) hit a version-mismatch error on Streamlit Cloud. It was resolved by re-exporting the model as `model_clean.h5` (loaded with `compile=False`) and pinning exact TensorFlow/Keras/Python versions — see `docs/project-report.md` § Cloud Deployment for details.

