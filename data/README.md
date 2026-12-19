# Dataset — Spaceship Titanic

## Fuente de los datos

Los datos utilizados en este proyecto provienen de la competición [Spaceship Titanic de Kaggle](https://www.kaggle.com/competitions/spaceship-titanic/data).

## Descripción

El conjunto de datos contiene información sobre los pasajeros de la nave Spaceship Titanic, utilizada para predecir si fueron transportados a otra dimensión.

## Archivos

| Archivo | Registros | Columnas | Descripción |
|---|---:|---:|---|
| `train.csv` | 8.693 | 14 | Datos etiquetados para entrenamiento, optimización y validación cruzada de los modelos. |
| `test.csv` | 4.277 | 13 | Datos sin etiquetar para generar predicciones destinadas a Kaggle. |
| `sample_submission.csv` | 4.277 | 2 | Formato de referencia para el envío de predicciones a Kaggle. |

## Variable objetivo

`Transported`: indica si un pasajero fue transportado a otra dimensión (`True` o `False`).

## Consideraciones

- Todos los modelos utilizan el mismo conjunto de datos original.
- Los archivos CSV se conservan sin modificaciones.
- La limpieza, el preprocesamiento y la creación de características se realizan en los notebooks.
- La evaluación de los modelos se realiza mediante validación cruzada sobre `train.csv`.
- Los datos pertenecen a su fuente original y se utilizan con fines académicos, sujetos a las condiciones establecidas por Kaggle.