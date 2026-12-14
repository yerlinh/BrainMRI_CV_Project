# BrainMRI_CV_Project
# Brain Tumor MRI Classification: Comparing Three Methods

**Course project:** CPS 4841(Computer Vision), Kean University, Fall 2026

## Problem
Given a single brain MRI scan, predict which of three tumor types it shows: **glioma**, **meningioma**, or **other brain tumor** (the dataset labels this class only as "Brain Tumor"). Different tumor types are treated differently, so an accurate classifier could give doctors a second opinion. This project compares three approaches:

1. **HOG + SVM**: a traditional baseline using hand-designed edge features
2. **Small CNN**: a convolutional neural network trained from scratch
3. **ResNet-18**: transfer learning from a network pretrained on ImageNet

## Dataset
Bangladesh Brain Cancer MRI Dataset: 6,056 images (512 × 512), 3 nearly balanced classes.

| Class | Folder | Images |
|---|---|---|
| Glioma | `brain_glioma` | 2,004 |
| Meningioma | `brain_menin` | 2,004 |
| Other brain tumor | `brain_tumor` | 2,048 |

- Kaggle: https://www.kaggle.com/datasets/orvile/brain-cancer-mri-dataset
- Original source: https://data.mendeley.com/datasets/mk56jw9rns/1

The images are not stored in this repository. Each notebook downloads them with `kagglehub`.

**Split:** about 71% train / 14% validation / 14% test, stratified by class, seed 42. Exact and near-duplicate images (MD5 + 256-bit perceptual hash) are kept in the same split, so no model is tested on a copy of a training image. All three methods use the same split, saved in `splits/splits.xlsx`.

## How to run
Open each notebook in Google Colab and run all cells in order (**Runtime → Run all**). Methods 2 and 3 need a GPU pf T4.

| Order | Notebook | What it does |
|---|---|---|
| 0 | `brainMRI_dataset_exploration.ipynb` | Class counts, sample images, duplicate check |
| 1 | `00_data_split.ipynb` | Creates the shared duplicate-aware split → `splits.xlsx` |
| 2 | `[Method 1 notebook name].ipynb` | Method 1: HOG features + SVM |
| 3 | `M2_small_cnn.ipynb` | Method 2: small CNN trained from scratch |
| 4 | `[Method 3 notebook name].ipynb` | Method 3: ResNet-18 transfer learning |
| 5 | `[comparison notebook name].ipynb` | Comparison table, charts, and error analysis |


Colab links: 
|---|---|
|0| 
|1|
|2| https://colab.research.google.com/drive/11NNdWopN6uVN8K4tKxqgZbmjW-eU93rY?usp=sharing |
|3| https://colab.research.google.com/drive/1O6rGBQuotj9g8oYHmAcHRrkftYZAlgAW?usp=sharing |
|4| https://colab.research.google.com/drive/1hfaYh_LHX77ql4qrZBL3YiZ6CjTpYNOg?usp=sharing |
|5| https://colab.research.google.com/drive/1H9LDK8Bi4qXmACmycI1vB6f_tNL3j6hH?usp=sharing |


## Implementation details

| | HOG + SVM | Small CNN | ResNet-18 |
|---|---|---|---|
| Input | Grayscale, 128 × 128 | Grayscale, 128 × 128 | Grayscale copied to 3 channels, 224 × 224 |
| Augmentation | None | Random flip, ±10° rotation, ±8 px shift | Same as Small CNN |
| Model | HOG (9 orientations, 16 × 16 cells, 2 × 2 blocks) → RBF SVM | 4 conv blocks (32 → 256 filters), global avg. pooling, dropout 0.3 | ResNet-18 (ImageNet weights), last layer → 3 classes, all layers fine-tuned |
| Loss / optimizer | SVM hinge loss | Cross-entropy / Adam | Cross-entropy / AdamW |
| Learning rate, epochs | — | 0.001 (cosine), 30 epochs, batch 64 | 0.0001 (cosine), 15 epochs, batch 32 |
| Model selection | C from {0.1, 1, 10, 100} by validation macro F1 → C = 10 | Best epoch by validation macro F1 | Best epoch by validation macro F1 |
| Parameters | 1,764 features | 1,173,411 | 11,178,051 |

## Results (test set, 866 images, macro-averaged)

| Rank | Method | Accuracy | Precision | Recall | F1 | Test errors | Parameters | Train time |
|---|---|---|---|---|---|---|---|---|
| 1 | ResNet-18 (transfer learning) | 0.9988 | 0.9988 | 0.9989 | 0.9989 | 1 | 11,178,051 | 259 s |
| 2 | Small CNN (from scratch) | 0.9942 | 0.9943 | 0.9942 | 0.9942 | 5 | 1,173,411 | 252 s |
| 3 | HOG + SVM | 0.8718 | 0.8708 | 0.8713 | 0.8709 | 111 | — (1,764 features) | 17 s |

**F1-score per tumor type**

| Class | ResNet-18 | Small CNN | HOG + SVM |
|---|---|---|---|
| Glioma | 1.0000 | 0.9930 | 0.8612 |
| Meningioma | 0.9983 | 0.9913 | 0.8239 |
| Other brain tumor | 0.9983 | 0.9983 | 0.9277 |

- **Ranking:** ResNet-18 > Small CNN > HOG + SVM.
- **HOG + SVM** mostly confuses glioma and meningioma (68 of its 111 errors). Meningioma is its hardest class.
- **Small CNN:** 4 of its 5 errors are gliomas predicted as meningioma. **ResNet-18:** its single error is an "other tumor" scan predicted as meningioma.
- **Run-to-run variation:** GPU training is not fully deterministic, so re-running the neural networks gives slightly different results (an earlier ResNet-18 run made 3 errors instead of 1). The gap between the two CNNs is only a few images and is not meaningful.
- **Error analysis:** 12 misclassified test images were examined (1 ResNet-18, 5 Small CNN, 6 HOG + SVM). Main patterns: round, well-defined tumors predicted as meningioma; slices where the tumor is small or not visible (top of the head, skull base); unusual views (side view).
- **Limitation:** the dataset has no patient IDs, so slices from the same patient may appear in both train and test, and the duplicate check does not catch flipped copies (one was found among the errors). Accuracy on new patients from another hospital would likely be lower.

Result files (`.xlsx`) and figures (confusion matrices, training curves, error grids) are in the `results/` folder.

## Source and AI Disclosure

| Source / tool | Used for | My own changes |
|---|---|---|
| Bangladesh Brain Cancer MRI Dataset (Kaggle / Mendeley Data) | Images and labels | Built my own duplicate-aware split |
| Dalal & Triggs (2005), HOG; scikit-image; scikit-learn | Method 1 | Chose parameters; validation search for C |

I did use Claude for certain parts of my methods, but I acknowledge that in the code
and label that parts where I used Clause to correct it.

**A case where the AI was wrong:** One thing Claude got wrong is that it tried to name brain_tumor as pituitary tumor for some reason, but I didn't change it like it said to.
