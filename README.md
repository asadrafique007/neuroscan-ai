# NeuroScan AI — Brain Tumor Classification

Hybrid CNN–Transformer brain tumor classifier built as a Final Year Project (2025–2026) at Emerson University Multan.

It classifies MRI scans into 4 classes: **Glioma, Meningioma, Pituitary, No Tumor**.

## What was done

The project was built in three stages, in order. Each notebook is a stage — run them in order to see how the model improved.

### 1. CNN with a merged dataset — `01_classify-brain-tumor-mri-cnn-with-merged-dataset.ipynb`
- Merged several brain tumor MRI sources into one dataset, with a clean Training / Testing folder structure.
- Inspected image counts per class, checked the data, and did data cleaning and visualisation.
- Trained a first CNN baseline.

**Result: 67.12% test accuracy** (1,311 test images).

### 2. Pre-trained model — `02_brain-tumor-classification-using-pre-trained-model.ipynb`
- Trained the merged dataset on a pre-trained model (transfer learning), with TensorFlow/Keras, 224×224 images, batch size 32.

**Result: 93.75% final test accuracy.**

### 3. EfficientNetB0 + Transformer — `03_brain-tumor-classification-transformer-integration.ipynb`
- Built the final hybrid model: **EfficientNetB0 + Transformer Encoder**.
- Cleaned the test set before evaluation: leakage removal took the raw test set from 1,311 to 1,208 images, and de-duplication to **1,205 clean test images**.
- Saved the best model by validation accuracy and reloaded it before evaluation.

**Result: 97.59% test accuracy on 1,205 clean test images** — about 97.5% overall, as reported on the CV.

## Results

| Stage | Model | Test accuracy |
| --- | --- | --- |
| 1 | CNN baseline, merged dataset | 67.12% |
| 2 | Pre-trained model | 93.75% |
| 3 | EfficientNetB0 + Transformer | 97.59% |

## Dataset

Merged brain tumor MRI dataset (12k images), published on Kaggle by the author as `merged-brain-tumor-dataset-12k`. The dataset itself is not included in this repo — the notebooks point to it at `/kaggle/input/datasets/asad36302/merged-brain-tumor-dataset-12k`.

Kaggle profile: https://www.kaggle.com/asad36302

## How to run

1. Open the notebooks on Kaggle, or in Jupyter.
2. Point the dataset path to the merged brain tumor dataset.
3. Run the notebooks in order: 01, then 02, then 03.

The notebooks were written for the Kaggle Python environment (TensorFlow/Keras, NumPy, Pandas, Matplotlib, scikit-learn).

## Author

Malik Muhammad Asad Rafiq — BSIT, Emerson University Multan (2022–2026).
