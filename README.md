# Clasificación automática de sueños y pesadillas con IA

Este proyecto utiliza un **modelo de lenguaje natural (NLP) basado en DistilBERT** para **clasificar textos** extraídos de Reddit como **sueños** o **pesadillas**. Incluye scraping de datos, preprocesamiento, entrenamiento del modelo, evaluación de resultados y visualizaciones en Power BI.

## 🔗 Demo en Hugging Face
El modelo está desplegado y disponible para probarlo directamente [aquí](https://huggingface.co/spaces/antonio-c-654/space_suenos_pesadillas_distilbert).

## 🎯 Objetivo
Desarrollar un sistema capaz de analizar texto subjetivo relacionado con el subconsciente humano y clasificarlo automáticamente como sueño o pesadilla mediante IA.

## 🛠️ Tecnologías utilizadas
- **Python (PyTorch)**
- **Transformers (Hugging Face) — DistilBERT**
- **PRAW (API de Reddit)**
- **MongoDB Compass**
- **Power BI**
- **Trello** (gestión de tareas)

## 📂 Estructura del proyecto

- 📁 dashboard de Power BI/
→ Visualizaciones y gráficos.

- 📁 modelo final/
→ Modelo entrenado listo para ser cargado e inferir. ``[No incluido debido a su peso (250 MB)]``

- 📁 datasets e historial de experimentos/
→ Datasets procesados (CSV) y el historial de hiperparámetros y métricas (JSON).

- 📁 codigo en notebooks de Google Colab/
→ Contiene el código ejecutable del proyecto (scraping, limpieza, entrenamiento, evaluación).

- 📁 estructura_collections_mongo/
→ Estructura usada en MongoDB.

## 📊 Resultados
- **F1-Score:** 80.18% (métrica principal del modelo)
- Buen rendimiento identificando pesadillas.
- Dataset: 1717 textos reales extraídos de Reddit.

![Prediccion del modelo](assets/images/prediccion_modelo.png)

## 📈 Visualizaciones (Power BI)
- Wordclouds por tipo de texto.
- Heatmap de frecuencias léxicas.
- Distribución de palabras relevantes.

![Frecuencia de palabras por Label](<assets/images/Frecuencia de palabras por Label.png>)