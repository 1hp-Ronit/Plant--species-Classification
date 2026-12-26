# Plant species classification

A Streamlit page that predicts an iris species from four measurements: sepal length and width, petal length and width.

It fits a `RandomForestClassifier` on scikit-learn's built-in iris dataset at startup and serves the prediction through a form. Despite the name, this classifies the iris measurements rather than plant photographs - there is no image model here.

```bash
pip install -r requirements.txt
streamlit run classification.py
```

`classification.py` is the whole app: cached data loading, the model fit, and the four input widgets with the predicted species.
