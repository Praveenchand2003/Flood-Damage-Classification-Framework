# Flood Damage Classification Framework

An image-classification project exploring deep-learning approaches for categorising flood-related damage images. The notebook documents image preprocessing, augmentation, model training, and evaluation.

## Project workflow

The existing notebook describes the following workflow:

1. Load the flood-classification image dataset.
2. Preprocess images and prepare labels.
3. Apply data augmentation.
4. Train a custom Convolutional Neural Network (CNN).
5. Train a MobileNetV2 transfer-learning model.
6. Evaluate model performance using accuracy/loss curves, confusion matrices, and classification reports.

## Dataset

The project uses the [Flood Classification Dataset on Kaggle](https://www.kaggle.com/datasets/dhawalsrivastava2583/flood-classification-dataset).

Download the dataset and attach it to your Kaggle Notebook, or configure the notebook's data path for your local environment. Check the notebook for the exact expected folder layout and class names.

## Repository contents

- `flood-damage-classification-framework-ipynb.ipynb` — main experiment notebook.
- `requirements.txt` — Python package dependencies.

## Setup

Python 3.10 or newer is recommended. Create and activate a virtual environment:

```bash
python -m venv .venv
```

- Windows: `.venv\\Scripts\\activate`
- macOS/Linux: `source .venv/bin/activate`

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Open `flood-damage-classification-framework-ipynb.ipynb` and run the cells in order. If you use Kaggle, attach the dataset and enable a GPU accelerator if available. A GPU is optional but can reduce training time.

## Evaluation and reporting

The notebook includes code for accuracy/loss curves, confusion matrices, and classification reports. Add the final verified metrics here after running the notebook. Do not report an accuracy figure unless it is reproducible from the saved experiment.

For a meaningful model comparison, use the same train/validation/test split for both models and report per-class precision, recall, and F1-score in addition to accuracy.

## Limitations

This repository currently documents a notebook workflow rather than a deployed prediction service. Performance depends on dataset quality, class balance, image preprocessing, and the evaluation split. Predictions should not be treated as a substitute for professional flood-damage assessment.

## Author

**Praveen Chand Somarouthu**
