# Evaluación de Modelos de Aprendizaje Automático para la Predicción de Enfermedades Cardíacas

Este repositorio contiene el notebook **`Modelos.ipynb`**, en el cual se desarrolla un estudio sobre distintos algoritmos de **Machine Learning** aplicados a la predicción de enfermedades cardíacas, utilizando el dataset **Heart Disease UCI**.

## 📌 Contenido
- Preprocesamiento de datos (tratamiento de valores nulos, codificación de variables, escalado).
- Balanceo de clases con **SMOTE**.
- Selección de características con **SelectKBest**.
- Entrenamiento y comparación de varios modelos:
  - Support Vector Machine (SVM)
  - Random Forest
  - Decision Tree
  - Multi-Layer Perceptron (MLPClassifier)
  - XGBoost
- Optimización de hiperparámetros con **GridSearchCV**.
- Evaluación mediante métricas de clasificación:
  - Accuracy
  - F1-Score
  - Classification Report
- Interpretabilidad de modelos con **SHAP**.

## 🛠️ Requisitos
Este proyecto fue desarrollado en **Python 3.8+** y requiere las siguientes librerías:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- xgboost
- shap
