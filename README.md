# ML Challenge - Spaceship Titanic

Actividad grupal de la asignatura Machine Learning del Máster en Inteligencia Artificial de la Universidad Europea.

## Descripción del proyecto

Para esta actividad elegimos el challenge Spaceship Titanic de Kaggle, cuyo objetivo es predecir si un pasajero fue transportado a otra dimensión a partir de la información disponible en el dataset.

Buscamos implementar diferentes modelos de clasificación, evaluar su rendimiento y comparar los resultados obtenidos.

## Dataset

Utilizamos los datos de la competición [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic/data).

Los archivos y su descripción se encuentran en el directorio [data/](data/).

## Organización del trabajo

Para poder avanzar en paralelo, decidimos que cada integrante trabajara en un modelo diferente. Antes de iniciar, acordamos utilizar el mismo dataset, código base, semilla aleatoria, estrategia de validación y métricas de evaluación.

La distribución de los modelos quedó de la siguiente manera:

| Integrante | Modelo |
|---|---|
| William | Logistic Regression |
| Diego | Decision Tree |
| Ángela | Random Forest |
| Juan | Support Vector Machine (SVM) |
| Rafael | Gaussian Naive Bayes |

Cada integrante se encarga del preprocesamiento específico, entrenamiento, ajuste de hiperparámetros y evaluación de su modelo.

El EDA general, la integración de los resultados, la comparación de los modelos y las conclusiones se trabajarán en conjunto. Para la elaboración del informe técnico utilizamos Overleaf.

## Metodología

Como equipo acordamos trabajar con las siguientes condiciones:

- Semilla aleatoria: 42.
- Código base común para la preparación de los datos y creación de variables.
- Preprocesamiento mediante pipelines, según las necesidades de cada modelo.
- Validación cruzada anidada con 5 folds externos y 3 folds internos.
- Ajuste de hiperparámetros mediante GridSearchCV.
- Métricas: Accuracy, Precision, Recall, F1-score y ROC-AUC.
- Accuracy de entrenamiento para analizar posibles problemas de sobreajuste.
- Generación de predicciones Out-of-Fold (OOF).

## Estructura del proyecto

```text
ml-challenge-spaceship-titanic/
├── data/              # Datos del challenge
├── docs/              # Informe técnico
├── notebooks/         # EDA, modelos y evaluación
├── results/           # Métricas, predicciones y gráficas
├── .gitignore
├── README.md
└── requirements.txt
```

## Instalación y ejecución

Clonar el repositorio:

```bash
git clone https://github.com/angiekroll/ml-challenge-spaceship-titanic.git
cd ml-challenge-spaceship-titanic
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Abrir el notebook correspondiente y ejecutar las celdas en orden.

## Resultados

| Modelo | Accuracy | Std | Train Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|---|
| Logistic Regression | 0.7920 | 0.0064 | 0.7929 | 0.7798 | 0.8180 | 0.7984 | 0.8799 |
| Decision Tree | 0.7866 | 0.0064 | 0.8295 | 0.7970 | 0.7748 | 0.7851 | 0.8766 |
| Random Forest | 0.8048 | 0.0096 | 0.8858 | 0.8117 | 0.7974 | 0.8045 | 0.8928 |
| SVM | 0.7990 | 0.0116 | 0.8230 | 0.7897 | 0.8191 | 0.8041 | 0.8765 |
| Gaussian Naive Bayes | 0.7807 | 0.0058 | 0.7815 | 0.7646 | 0.8159 | 0.7893 | 0.8549 |

## Conclusiones

Pendientes de la comparación de los resultados de los cinco modelos.

## Informe técnico

El informe técnico final estará disponible en el directorio [docs/](docs/).
