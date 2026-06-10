# Triaje-FIMAZ-ML: Comparativa de Modelos

Sistema inteligente para la clasificación automática de prioridades en consultas de estudiantes mediante técnicas de Machine Learning.

## Descripción
Este proyecto implementa y compara dos modelos de clasificación para categorizar consultas estudiantiles en niveles de prioridad (**Baja**, **Media**, **Alta**):
1. **Naive Bayes (MultinomialNB)**: Modelo principal para el triaje.
2. **Regresión Logística**: Modelo utilizado como comparativa para evaluar el rendimiento del clasificador.

## Estructura del Proyecto
- `Actividad_Final_NaiveBayes.ipynb`: Notebook con el flujo de trabajo del modelo Naive Bayes.
- `Actividad_Final_RegresiónLogística.ipynb`: Notebook con la implementación de Regresión Logística para comparativa.
- `requirements.txt`: Dependencias necesarias.
- `datasheet.md`: Documentación técnica del dataset.
- `student_query_train_5000.csv`: Dataset de entrenamiento.
- `student_query_test_1000.csv`: Dataset de prueba.

## Instrucciones
1. Clona este repositorio: `git clone https://github.com/jorgebalam077-cloud/Triaje-FIAMZ-ML.git`
2. Instala dependencias: `pip install -r requirements.txt`
3. Abre los notebooks en Google Colab o Jupyter.
4. **Nota:** Asegúrate de que los archivos CSV estén en la misma carpeta que los notebooks para su correcta importación.

## Resultados
Ambos modelos fueron evaluados con el mismo conjunto de datos para medir precisión, recall y F1-Score, permitiendo identificar la mejor arquitectura para el triaje automatizado.