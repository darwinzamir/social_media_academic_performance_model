# 📊 Social Media Academic Performance Prediction Model
MODELO PREDICTIVO DE RIESGO DE AFECTACION EN DESEMPEÑO ACADEMICO POR EL USO DE REDES SOCIALES A ESTUDIANTES ENTRE 18 y 24 AÑOS A NIVEL MUNDIAL

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Descripción

Este proyecto desarrolla un modelo de Machine Learning para predecir si el uso de redes sociales afecta el desempeño académico en estudiantes entre 18 y 24 años.

El análisis incluye desde la exploración de datos (EDA) hasta la implementación y evaluación de múltiples modelos de clasificación.

---

## 🎯 Objetivo

Construir un modelo predictivo que permita identificar el riesgo de afectación en el desempeño académico basado en:

- Uso de redes sociales  
- Hábitos de sueño  
- Nivel académico  
- Variables demográficas  

---

## 📂 Dataset

El dataset contiene las siguientes variables:

- `Age` → Edad del estudiante  
- `Gender` → Género  
- `Academic_Level` → Nivel académico  
- `Avg_Daily_Usage_Hours` → Horas promedio de uso de redes sociales  
- `Most_Used_Platform` → Plataforma más utilizada  
- `Sleep_Hours_Per_Night` → Horas de sueño  
- `Relationship_Status` → Estado sentimental  
- `Affects_Academic_Performance` → Variable objetivo (Yes/No)  

---

## ⚙️ Tecnologías utilizadas

- Python 🐍  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- XGBoost  
- LazyPredict  

---

## 🔍 Flujo del proyecto

### 1. Carga de datos
- Lectura del dataset con Pandas  
- Inspección inicial (`head`, `info`)  

### 2. Limpieza de datos
- Eliminación de valores nulos  
- Eliminación de duplicados  

### 3. Transformación de datos
- Codificación de variables categóricas (LabelEncoder)  
- Escalado de datos (MinMaxScaler)  

### 4. Análisis Exploratorio (EDA)
- Estadísticas descriptivas  
- Histogramas  
- Boxplots  
- Matriz de correlación  
- Análisis univariado y bivariado  

### 5. Modelado
Se entrenaron los siguientes modelos:

- K-Nearest Neighbors (KNN)  
- Naive Bayes  
- Árbol de Decisión  
- Random Forest  
- XGBoost  
- LazyPredict (comparación automática)  

### 6. Evaluación
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Matriz de confusión  

---

## 📊 Resultados

- Modelos como **Random Forest** y **XGBoost** presentan mejor desempeño  
- Variables más influyentes:
  - Horas de uso de redes sociales  
  - Horas de sueño  
  - Nivel académico  

---

## ▶️ Cómo ejecutar el proyecto

### 1. Clonar repositorio

```bash
git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio
