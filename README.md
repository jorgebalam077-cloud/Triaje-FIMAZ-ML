# Triaje-FIMAZ-ML

Sistema inteligente para la clasificación automática de prioridades en consultas de estudiantes mediante técnicas de Machine Learning (Naive Bayes).

## Descripción
Este proyecto implementa un modelo capaz de clasificar consultas estudiantiles en tres niveles de prioridad: **Baja**, **Media** y **Alta**, optimizando la gestión de trámites administrativos.

## Estructura del Proyecto
- `Actividad_Final_NaiveBayes.ipynb`: Notebook principal con el flujo de trabajo (preprocesamiento, entrenamiento y evaluación).
- `requirements.txt`: Dependencias del proyecto.
- `datasheet.md`: Documentación técnica del dataset.
- `student_query_train_5000.csv`: Dataset de entrenamiento (5,000 muestras).
- `student_query_test_1000.csv`: Dataset de prueba (1,000 muestras).

## Instrucciones de Instalación
1. Clona este repositorio:
   `git clone https://github.com/jorgebalam077-cloud/Triaje-FIAMZ-ML.git`
2. Instala las dependencias necesarias:
   `pip install -r requirements.txt`

## Ejecución
Para ejecutar el análisis:
1. Abre el archivo `Actividad_Final_NaiveBayes.ipynb` en Google Colab o Jupyter.
2. **Nota Importante:** Asegúrate de que los archivos `student_query_train_5000.csv` y `student_query_test_1000.csv` estén cargados en el mismo directorio que el notebook para que el código pueda importarlos correctamente.
3. Ejecuta todas las celdas para reentrenar el modelo y realizar pruebas.

## Resultados
El modelo alcanza una precisión (Accuracy) de 1.0 en el conjunto de prueba, validado mediante cross-validation, confirmando la eficacia del algoritmo Naive Bayes para este caso de uso.