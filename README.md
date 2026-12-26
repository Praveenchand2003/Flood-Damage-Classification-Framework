[![Validate notebooks](https://github.com/Praveenchand2003/Flood-Damage-Classification-Framework/actions/workflows/validate-notebooks.yml/badge.svg)](https://github.com/Praveenchand2003/Flood-Damage-Classification-Framework/actions/workflows/validate-notebooks.yml)

# Flood Damage Classification Framework

An image-classification project comparing a custom Convolutional Neural Network (CNN) with MobileNetV2 transfer learning for binary flood-image classification.

## Workflow

1. Load and validate the two image classes.
2. Inspect class balance and representative images.
3. Split images into training, validation, and test sets.
4. Resize and normalize images; apply augmentation to training batches.
5. Train a custom CNN.
6. Train a MobileNetV2 transfer-learning model.
7. Compare test performance with accuracy, loss, confusion matrices, and classification reports.

## Dataset

The project uses the [Flood Classification Dataset on Kaggle](https://www.kaggle.com/datasets/dhawalsrivastava2583/flood-classification-dataset).

The expected directory structure is:

```text
Dataset/
├── Flood Images/
└── Non Flood Images/
```

Attach the dataset in Kaggle Notebooks, or set the `FLOOD_DATASET_DIR` environment variable to the full path of the `Dataset` directory when running locally.

## Repository contents

- `flood-damage-classification-framework-ipynb.ipynb` — full experiment notebook.
- `requirements.txt` — Python dependencies, including TensorFlow and Pillow.
- `.gitignore` — excludes local datasets, environments, and generated model files.

## Setup

Python 3.10 or newer is recommended. Create and activate a virtual environment:

```bash
python -m venv .venv
```

- Windows: `.venv\\Scripts\\activate`
- macOS/Linux: `source .venv/bin/activate`

Install dependencies and launch Jupyter:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

Open the notebook and run cells in order. A GPU is optional but can reduce training time. MobileNetV2 preprocessing is handled in the model so its input is mapped to the range expected by the pretrained network.

## Evaluation

The notebook reports test-set accuracy and loss, confusion matrices, and per-class precision, recall, and F1-score for both models. It also creates `flood_model_comparison.csv` and saves both trained models.

Add the final verified metrics here only after rerunning the notebook. Use the same fixed test split for both models, and do not tune model settings against the test set.

## Limitations

This is an experimental image-classification prototype, not a validated operational flood-assessment system. Performance depends on dataset coverage, image quality, class balance, and the representativeness of the held-out images. Similar or duplicate images across splits can inflate evaluation scores and should be checked in future iterations.

## Author

**Praveen Chand Somarouthu**

## Notebook validation

Run `python scripts/validate_notebooks.py` to check notebook JSON and Python cell syntax locally. GitHub Actions runs the same check on pushes and pull requests.
