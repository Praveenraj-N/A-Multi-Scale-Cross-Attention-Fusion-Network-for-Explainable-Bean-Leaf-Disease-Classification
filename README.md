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
