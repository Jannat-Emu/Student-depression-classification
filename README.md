# Student-depression-classification
Predicting depression levels in university students from survey data, comparing Logistic Regression, KNN and a Neural Network (Python, scikit-learn, TensorFlow).
# Student Depression Classification

Predicting six levels of depression in university students from survey data (1,977 responses), comparing Logistic Regression, KNN and a Neural Network.

## Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (most common class) | 25.1% | - |
| **Logistic Regression** | **50.7%** | **0.41** |
| KNN | 45.5% | 0.38 |
| Neural Network | 43.1% | 0.38 |

The depression questions and total score were removed from the inputs because they caused data leakage.

## Tools

Python, pandas, scikit-learn, TensorFlow/Keras, Seaborn

*Group project, BRAC University, 2025*
