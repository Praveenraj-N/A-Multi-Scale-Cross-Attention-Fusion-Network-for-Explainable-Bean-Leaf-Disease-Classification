Claude Coding Handoff --- MSCAF-Net Bean Leaf Disease Classification
Purpose
This is a project handoff for Claude to continue coding the user's
MSCAF-Net bean leaf disease classification project. The user wants a
clean, step-by-step Google Colab implementation of the IEEE base paper
first, then their proposed MSCAF-Net improvement.

Important working rules: - Explain every step simply and in detail. -
Give code in logical cells, not one giant script. - Verify outputs
before moving to the next major stage. - Keep the base-paper
implementation separate from the proposed MSCAF-Net implementation. -
Never fabricate unspecified paper details. - Never manipulate results to
force the paper's reported accuracy. - Clearly distinguish paper-stated
facts from implementation assumptions.
1. Project
Project: MSCAF-Net

Task: Bean leaf disease image classification.

Base paper: "An Explainable Deep Learning Network With Transformer and
Custom CNN for Bean Leaf Disease Classification" Authors: R. Karthik, R.
Aswin, K. S. Geetha, K. Suganthi IEEE Access, 2025 DOI:
10.1109/ACCESS.2025.3546017

Base paper components: - Pyramid Vision Transformer (PVT v2) - Group
Context Aware Depthwise Shuffle Network (GCADSN) - Final-stage feature
fusion - Global Average Pooling - Classifier / Softmax - Grad-CAM
explainability

Reported results: - Accuracy about 97.66% / 97.67% depending on
rounding/location - Precision 97.83% - Recall 97.67% - F1 97.67%

Do not promise exact reproduction. The paper does not expose every
low-level GCADSN detail or the complete original training/augmentation
source code.
2. Research plan
Phase A: Base paper reproduction
Implement:

Input → preprocessing → PVT v2 → GCADSN → final-stage fusion → GAP →
classifier → Softmax/logits → evaluation → Grad-CAM

Goal: reproduce the paper as closely as the published information
allows.
Phase B: Proposed MSCAF-Net
After the baseline is frozen, implement: - Multi-scale fusion -
Bidirectional cross-attention at each stage - Adaptive scale
aggregation/gating - GAP - FC classifier - Grad-CAM++

Then compare against the base-paper baseline.

DO NOT add these proposed components to the baseline.
3. Proposed MSCAF-Net architecture
Concept:

PVT Stage 1 + GCADSN Stage 1 → Bidirectional Cross-Attention → F1

PVT Stage 2 + GCADSN Stage 2 → Bidirectional Cross-Attention → F2

PVT Stage 3 + GCADSN Stage 3 → Bidirectional Cross-Attention → F3

PVT Stage 4 + GCADSN Stage 4 → Bidirectional Cross-Attention → F4

F1, F2, F3, F4 → Adaptive Scale Aggregation/Gating → GAP → FC → Softmax

Review-1 proposed settings belong ONLY to MSCAF-Net: - Input 288×288 -
AdamW - Differential learning rates - Warmup + cosine schedule - Label
smoothing - Gradient clipping - Multi-run evaluation - Grad-CAM++

Base paper uses 224×224.
4. Dataset
Dataset: AI-Lab-Makerere / iBean / Beans.

Classes: - angular_leaf_spot - bean_rust - healthy

User had the dataset on their computer under: Project 1 Important/

It contained: - train/ - validation/ - test/ - train.zip -
validation.zip - test.zip

The user uploaded the three ZIP files to Google Drive:

My Drive/ └── MSCAF-Net/ ├── train.zip ├── validation.zip └── test.zip

They mounted Drive in Colab and extracted to:

/content/beans

Current structure:

/content/beans/ ├── train/ │ ├── angular_leaf_spot/ │ ├── bean_rust/ │
└── healthy/ ├── validation/ │ ├── angular_leaf_spot/ │ ├── bean_rust/ │
└── healthy/ └── test/ ├── angular_leaf_spot/ ├── bean_rust/ └──
healthy/
5. Verified original dataset counts
The user actually verified:

TRAIN: - angular_leaf_spot: 345 - bean_rust: 348 - healthy: 341 - Total:
1034

VALIDATION: - angular_leaf_spot: 44 - bean_rust: 45 - healthy: 44 -
Total: 133

TEST: - angular_leaf_spot: 43 - bean_rust: 43 - healthy: 42 - Total: 128

Total = 1295.

The paper/source description says 1296 original images, so there is a
one-image discrepancy. Do not invent or add a missing image. Document
the discrepancy.
6. Verified image properties
The user checked multiple images.

Properties: - 500×500 - RGB

They also visually inspected examples of all three classes.

Observed variation: - leaf orientation - soil/background - lighting -
leaf position - leaf size - disease spot appearance
7. Base paper augmentation
The paper says training and validation subsets were independently
augmented.

Specified operations: - +30° rotation - -30° rotation - +60° rotation -
-60° rotation - horizontal flip - vertical flip - horizontal
translation - vertical translation

The paper reports: - augmented training set = 13,442 - augmented
validation set = 1,729

Test set should remain unaugmented for final evaluation.

IMPORTANT: The paper does NOT provide the complete
augmentation-generation script, exact copy schedule, exact
probabilities, or exact translation magnitude in the available material.

Therefore: - Reproduce the listed operations. - Clearly label
unspecified implementation choices as assumptions. - Do not say "the
paper uses 10% translation" unless the paper actually states it.
8. Previous augmentation mistake and correction
First augmentation implementation randomly sampled images globally and
produced:

TRAIN: - angular_leaf_spot: 4599 - bean_rust: 4498 - healthy: 4345

VALIDATION: - angular_leaf_spot: 576 - bean_rust: 575 - healthy: 578

Totals were correct but class expansion was uneven.

This was recognized as a problem.

The incorrect directory: /content/beans_augmented

was deleted.

A corrected deterministic augmentation reconstruction was then created.

Target training class counts: - angular_leaf_spot: 4485 - bean_rust:
4524 - healthy: 4433 - Total: 13442

Target validation class counts: - angular_leaf_spot: 572 - bean_rust:
585 - healthy: 572 - Total: 1729

Test: - 43 / 43 / 42 - Total 128 - copied unchanged

Corrected augmented dataset: /content/beans_augmented

The corrected augmentation was reported by the user as completed.

The reconstruction used a 10% image-dimension shift for
horizontal/vertical translation because the paper did not specify the
magnitude. This is an implementation assumption, not a paper-stated
parameter.
9. Base-paper preprocessing
Base-paper model input: 224×224×3

Original: 500×500 RGB

Pipeline:

500×500 RGB → paper-specified augmentation → resize 224×224 → ToTensor →
normalization → PVT + GCADSN

For the PyTorch implementation, planned normalization: mean = \(0.485,
0.456, 0.406\) std = \(0.229, 0.224, 0.225\)

IMPORTANT: These ImageNet normalization values are a standard
implementation choice. Do not claim the base paper explicitly specified
these exact constants unless verified.

Since augmentation was already generated physically, do not apply random
augmentation again in the transform.

Train/validation/test transforms: Resize(224,224) → ToTensor → Normalize

Test must have no random augmentation.
10. Dataset/DataLoader
Use torchvision.datasets.ImageFolder.

Expected class mapping: - angular_leaf_spot = 0 - bean_rust = 1 -
healthy = 2

For Colab: - batch size = 32 if memory permits - train shuffle=True -
validation shuffle=False - test shuffle=False - num_workers around 2 -
pin_memory=True

Single preprocessed image: \(3, 224, 224\)

Batch: \(32, 3, 224, 224\)
11. PVT v2
Base paper uses PVT v2 as the Transformer branch.

Recommended PyTorch implementation:
timm.create_model("pvt_v2_b2.in1k", pretrained=True, features_only=True, out_indices=(0,1,2,3))

Expected feature shapes for 224×224: - Stage 1: \(B, 64, 56, 56\) -
Stage 2: \(B, 128, 28, 28\) - Stage 3: \(B, 320, 14, 14\) - Stage 4:
\(B, 512, 7, 7\)

The user previously verified these shapes in VS Code.

PVT role: - hierarchical representation - global/long-range context -
transformer feature extraction
12. GCADSN
GCADSN = Group Context Aware Depthwise Shuffle Network.

The paper describes: - Batch Normalization - GSDW blocks - 2D
convolution layers - final Global Context Network (GCN) - penultimate
layer generates 48 channels - GSDW combines: 1. Group Convolution 2.
Channel Shuffle 3. Depthwise-Separable Convolution - BN after GSDW
blocks - GCN incorporates global contextual information

IMPORTANT: The published material does not provide every numerical
layer-by-layer parameter. A PyTorch implementation is therefore a
reconstruction based on the paper's architecture description unless the
original author source code is obtained.

Do not claim a reconstruction is the exact authors' code.
13. Previous GCADSN reconstruction
Previous VS Code reconstruction used: - Stage 1: \(B, 6, 56, 56\) -
Stage 2: \(B, 9, 28, 28\) - Stage 3: \(B, 12, 14, 14\) - Stage 4: \(B,
24, 7, 7\)

This aligns with the Review-1 proposed MSCAF-Net stage specification.

It should NOT automatically be called the exact base-paper GCADSN
architecture.

Previous components: - ChannelShuffle - GroupConv -
DepthwiseSeparableConv - GSDWBlock - GlobalContextNetwork -
GCADSNBackbone
14. Base-paper fusion
Base paper performs final/late-stage feature fusion.

Concept:

PVT final feature: \(B, 512, 7, 7\)

GCADSN final feature: \(B, 24, 7, 7\)

Concatenate channels: \(B, 536, 7, 7\)

Then: Global Average Pooling → \(B, 536, 1, 1\) → flatten → \(B, 536\) →
classifier

Previous implementation used: Linear(536, 256) GELU Dropout(0.3)
Linear(256, 3)

Treat exact classifier dimensions/dropout as implementation details
unless explicitly verified from the paper.

The base-paper conceptual fusion is final-stage/depthwise/channel
concatenation, not multi-stage cross-attention.
15. Previous VS Code baseline result
The user previously trained a reconstructed PVT+GCADSN baseline in VS
Code.

Environment: - Windows - Python 3.12.10 - NVIDIA GTX 1650 4 GB - PyTorch
2.11.0+cu126 - torchvision 0.26.0+cu126 - timm 1.0.28

Training: - batch size 8 - 50 epochs - learning rate 1e-3 - weight decay
1e-4 - RAdam - CrossEntropyLoss - seed 42

Best validation accuracy: 98.53%

Test: - Accuracy 96.88% - Precision 96.91% - Recall 96.88% - F1 96.88%

Classification report: angular_leaf_spot: precision 0.9545 recall 0.9767
f1 0.9655 support 43

bean_rust: precision 0.9535 recall 0.9535 f1 0.9535 support 43

healthy: precision 1.0000 recall 0.9762 f1 0.9880 support 42

Confusion matrix: \(\[42, 1, 0\), \(2, 41, 0\), \(0, 1, 41\)]

Total correct = 124/128 = 96.875%.

One more correct test prediction would make 125/128 = 97.65625%, which
is numerically very close to the paper's reported value. This
illustrates why a 128-image test set can produce noticeable percentage
differences.
16. Previous checkpoint issue
Checkpoint file: checkpoints/baseline_best.pth

Checkpoint keys: - epoch - model_state_dict - optimizer_state_dict -
validation_accuracy

The checkpoint inspection printed: epoch = 1 validation_accuracy =
0.9852941176470589

The epoch metadata should not be interpreted without checking the exact
saving logic.
17. Why reproduce the base paper first?
The research story should be:

Base paper → faithful reproduction → freeze baseline → proposed
MSCAF-Net → controlled comparison

Do not optimize the baseline just to force 97.67%.

The goal is: - reproduce as closely as possible - document differences -
establish a trustworthy baseline - then test whether the proposed fusion
strategy improves it
18. Planned final base-paper notebook order
1. GPU check
2. Install dependencies
3. Mount Google Drive
4. Extract dataset
5. Verify dataset counts
6. Verify image dimensions and RGB
7. Visualize original images
8. Visualize class distribution
9. Visualize augmentation operations
10. Generate/reconstruct augmented train/validation sets
11. Verify augmented counts and class distribution
12. Build resize + tensor + normalization transforms
13. Inspect one preprocessed tensor
14. Inverse-normalize and visualize a preprocessed image
15. Build DataLoaders
16. Inspect batch shape
17. Build PVT v2
18. Verify PVT stage shapes
19. Build GCADSN
20. Verify GCADSN stage shapes
21. Build complete base PVT+GCADSN model
22. Verify final fusion tensor shape
23. Define loss and RAdam optimizer
24. Train
25. Save best checkpoint and history
26. Plot training/validation accuracy
27. Plot training/validation loss
28. Evaluate test set
29. Accuracy
30. Precision
31. Recall
32. F1
33. Classification report
34. Confusion matrix image
35. Combined analysis figure
36. Grad-CAM
37. Final comparison with paper
19. Visualization requirements
The user wants figures similar to:

(a) Training and Validation Accuracy
(b) Training and Validation Loss
(c) Confusion Matrix

The code should save figures, for example: -
training_validation_accuracy.png - training_validation_loss.png -
confusion_matrix.png - base_paper_analysis.png

Also save: - metrics JSON/TXT - checkpoint - training history

The visualization should be generated in Colab using matplotlib/seaborn
as appropriate.
20. Grad-CAM
The base paper uses Grad-CAM explainability.

Pipeline: bean leaf → model prediction → gradients/features → Grad-CAM →
heatmap → overlay

The purpose is to show which regions influenced the classification.

Later, the proposed MSCAF-Net should use Grad-CAM++ according to the
user's Review-1 proposal.
21. Important base vs proposed configuration table
BASE PAPER: - input: 224×224 - PVT v2 - GCADSN - final-stage fusion -
GAP - classifier - Softmax/logits - Grad-CAM

PROPOSED MSCAF-Net: - input: 288×288 - PVT v2 - GCADSN - multi-scale
fusion - bidirectional cross-attention - adaptive scale
aggregation/gating - GAP - classifier - Softmax/logits - Grad-CAM++

Never mix them.
22. Base-paper training configuration
Reported/target baseline configuration: - learning rate = 1e-3 - weight
decay = 0.0001 - batch size = 32 - optimizer = RAdam

The paper reports hyperparameter search over learning rate, weight
decay, batch size, and optimizer.

The paper's experimental environment was TensorFlow/Kaggle with a Tesla
P100.

Colab implementation can use a compatible PyTorch/timm setup, but should
be documented as a framework/environment reproduction rather than
claiming identical software.
23. How Claude should communicate
The user wants detailed teaching, not just code.

For every major step: 1. Explain what the step is. 2. Explain why it is
needed. 3. Give the exact code cell. 4. Explain important lines. 5.
State expected output. 6. Ask the user to send the output. 7. Only then
proceed to the next major step.

Use simple language and explain tensor shapes such as: \(B,C,H,W\).

The user often wants to know "why this and not something else", so
explain design choices.
24. Current status
Already completed in Colab: - Google Drive setup - dataset extraction -
original dataset count verification - original image size verification -
RGB verification - original image visualization - augmentation
visualization - corrected augmented dataset generation

Current augmented dataset intended: /content/beans_augmented

Immediate next action: Verify the corrected augmented class counts with:
import os
from collections import Counter
from torchvision import datasets

OUTPUT_DIR = "/content/beans_augmented"

for split in ["train", "validation", "test"]:
    dataset = datasets.ImageFolder(
        os.path.join(OUTPUT_DIR, split)
    )
    counts = Counter(dataset.targets)

    print("
" + "=" * 50)
    print(split.upper())
    print("=" * 50)

    for class_name, class_index in dataset.class_to_idx.items():
        print(f"{class_name}: {counts[class_index]}")

    print("TOTAL:", len(dataset))
Expected: TRAIN: angular_leaf_spot: 4485 bean_rust: 4524 healthy: 4433
TOTAL: 13442

VALIDATION: angular_leaf_spot: 572 bean_rust: 585 healthy: 572 TOTAL:
1729

TEST: angular_leaf_spot: 43 bean_rust: 43 healthy: 42 TOTAL: 128

If correct, next step is: - build preprocessing transforms - resize
500×500 → 224×224 - ToTensor - normalization - inspect one tensor -
inverse-normalized visualization - DataLoader - inspect batch shape

Do not start PVT until preprocessing is verified.
25. Scientific integrity
Never: - change test labels - alter predictions to match the paper -
delete difficult test examples - report validation accuracy as test
accuracy - claim exact architecture details that are not published -
claim 10% translation is explicitly in the paper - mix MSCAF-Net
settings into the base baseline
