# Iris Classification Flask API

A compact machine-learning serving example with a training script, serialized model, and API smoke tests.

## Why this project matters

The project demonstrates the boundary between a trained classifier and a JSON interface that another application can call.

## Run locally

```bash
git clone https://github.com/Arjun1443/iris.git
cd iris
python -m pip install flask numpy scikit-learn joblib pytest
python train_model.py
python -m pytest test_app.py -v
python app.py
```

Run from the repository root so the relative model path resolves.

## Example request

```bash
curl -X POST http://localhost:5000/predict -H "Content-Type: application/json" -d '{"features":[5.1,3.5,1.4,0.2]}'
```

Feature order: sepal length, sepal width, petal length, petal width. The response contains a `prediction` species label.

## Source guide

- `app.py`: Flask routes and model inference
- `train_model.py`: model training
- `test_app.py`: home and prediction smoke tests
- `iris_model.pkl`: saved model artifact

## Scope

An educational API prototype. The tests check successful requests; they do not establish robust input validation or model generalization. The app's error handler currently returns an error JSON body without explicitly setting an error HTTP status.
