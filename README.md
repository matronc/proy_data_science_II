# Proyecto Final de Machine Learning: Predicción de Churn en Telecomunicaciones

Pipeline reproducible de Machine Learning para predecir de manera proactiva qué clientes de una empresa de telecomunicaciones tienen alto riesgo de cancelar su servicio (*Churn*).

## Estructura del repositorio

```text
proy_data_science_II/
│
├── notebooks/
│   └── churn_prediction_pipeline.ipynb   # Pipeline completo end-to-end
├── requirements.txt                       # Dependencias del proyecto
└── README.md
```

## Problema y métricas

- **Tipo de problema:** Clasificación binaria supervisada.
- **Variable objetivo:** `Churn` (`1` = el cliente cancela el servicio, `0` = el cliente permanece).
- **Métrica principal:** ROC-AUC (objetivo ≥ 0.84).
- **Métrica de negocio:** Recall en la clase positiva (objetivo ≥ 78%), para minimizar los Falsos Negativos (clientes en riesgo no detectados).

## Datos

El dataset se descarga automáticamente desde una URL pública (Telco Customer Churn de IBM) al ejecutar el notebook, por lo que no es necesario almacenar datos localmente.

## Cómo reproducir el proyecto

1. Clonar el repositorio:
   ```powershell
   git clone https://github.com/matronc/proy_data_science_II.git
   cd proy_data_science_II
   ```
2. Crear un entorno virtual e instalar las dependencias:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Abrir [notebooks/churn_prediction_pipeline.ipynb](notebooks/churn_prediction_pipeline.ipynb) en VS Code o Jupyter y ejecutar todas las celdas en orden (de arriba hacia abajo).

## Contenido del pipeline

1. Formulación del problema y métricas de negocio.
2. Carga de datos vía API/URL pública.
3. Análisis exploratorio de datos (EDA).
4. Ingeniería de atributos y preprocesamiento (encoding, escalado, tratamiento de outliers).
5. Entrenamiento y comparación de modelos (Regresión Logística, Árbol de Decisión, XGBoost) con validación cruzada estratificada.
6. Optimización de hiperparámetros con `GridSearchCV` y `RandomizedSearchCV`.
7. Evaluación final sobre el conjunto de test y explicabilidad del modelo con SHAP.
