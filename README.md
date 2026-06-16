# Spam Detector

A simple email spam classification project built with scikit-learn.

The notebook trains a text classification pipeline with TF-IDF features and a decision tree classifier, then saves the trained model with `joblib`.

## Project Structure

```text
spam-detector/
|-- spamdetector.ipynb
|-- spam_model.pkl
|-- train.csv
|-- requirements.txt
`-- README.md
```

## Dataset

`train.csv` contains two columns:

- `email`: email text
- `label`: target class, where `0` is not spam and `1` is spam

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Open `spamdetector.ipynb` in Jupyter Notebook or JupyterLab and run the cells.

The trained model is saved as:

```text
spam_model.pkl
```

## Example

```python
import joblib

model = joblib.load("spam_model.pkl")
model.predict(["You won $5000! Click here!"])
```
