# MSCAF-Net

### A Multi-Scale Cross-Attention Fusion Network for Explainable Bean Leaf Disease Classification

MSCAF-Net is a deep learning framework designed for the automated identification and classification of bean leaf diseases. The framework integrates Pyramid Vision Transformer (PVT v2) and Group Context Aware Depthwise Shuffle Network (GCADSN) to capture complementary global contextual information and local disease-specific features.

Unlike conventional architectures that rely on final-stage feature fusion, MSCAF-Net introduces multi-scale bidirectional cross-attention and adaptive feature aggregation to enhance feature representation and disease classification.

## Key Features

- **Hybrid Architecture:** Combines Transformer-based and CNN-based feature extraction.
- **Multi-Scale Feature Fusion:** Integrates features from multiple hierarchical stages.
- **Bidirectional Cross-Attention:** Enables interaction between local and global feature representations.
- **Adaptive Feature Aggregation:** Dynamically determines the importance of different feature scales.
- **Explainable AI:** Utilizes Grad-CAM++ to visualize disease-specific regions influencing model predictions.
- **Disease Classification:** Identifies Angular Leaf Spot, Bean Rust, and Healthy bean leaves.
- **Performance Evaluation:** Evaluates classification performance using accuracy, precision, recall, F1-score, and confusion matrices.

## Technologies Used

- Python
- PyTorch
- Pyramid Vision Transformer v2
- GCADSN
- Multi-Head Cross-Attention
- Grad-CAM++
- NumPy
- Scikit-learn
- Matplotlib
- OpenCV

## Dataset

The framework utilizes the iBean dataset, consisting of 1,295 original RGB bean leaf images across three categories.

## Research Objective

To investigate whether multi-scale cross-attention fusion and adaptive feature aggregation can improve classification performance, feature representation, and model interpretability compared with conventional final-stage feature fusion architectures.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Praveenraj-N/A-Multi-Scale-Cross-Attention-Fusion-Network-for-Explainable-Bean-Leaf-Disease-Classification.git
cd A-Multi-Scale-Cross-Attention-Fusion-Network-for-Explainable-Bean-Leaf-Disease-Classification
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Dataset Preparation

Download the iBean dataset and extract it into the `data/beans/`
directory with separate training, validation, and testing folders.

## Model Implementation

### Dataset Verification

```bash
python -m experiments.check_dataset
```

### Data Augmentation

```bash
python -m preprocessing.augment_dataset
```

### Baseline Model Training

```bash
python -m training.train_baseline --mode fused --epochs 50
```

### MSCAF-Net Training

```bash
python -m training.train_baseline --mode mscaf --epochs 50 --mscaf-scales 28 14 7 --mscaf-heads 4 --fusion adaptive
```

### Model Evaluation

```bash
python -m evaluation.evaluate --help
```

## Running the Application

### Backend

```bash
cd backend
python -m uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Implementation Workflow

1. Dataset collection and verification
2. Image preprocessing and data augmentation
3. PVT v2 and GCADSN feature extraction
4. Multi-scale bidirectional cross-attention
5. Adaptive feature fusion
6. Model training and classification
7. Performance evaluation and ablation studies
8. Grad-CAM++ explainability
9. Web application deployment

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training and Validation Accuracy
- Training and Validation Loss

## Technologies Used

Python | PyTorch | Torchvision | Timm | NumPy | Scikit-learn |
Matplotlib | OpenCV | FastAPI | React | Tailwind CSS
