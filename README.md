# SMS Spam Classification & Topic Analysis (PLN)

Proyecto final: **Clasificación de SPAM y Análisis de Tópicos** en un **único notebook** (`proyecto_spam_end_to_end.ipynb`).

## Contenido
- EDA del dataset `spam.csv` (Kaggle, codificación `latin-1`).
- Preprocesamiento profesional (minúsculas, regex; NLTK con *fallback* offline).
- Vectorización **TF‑IDF** y partición Train/Test (80/20).
- Modelos: **Multinomial Naive Bayes** y **Regresión Logística**.
- Métricas: `classification_report` y **matrices de confusión**.
- **LDA** para tópicos en mensajes *spam* (gensim; *fallback* con scikit‑learn).
- Celdas Markdown con respuestas sobre negocio y conclusión técnica.

## Requisitos
```
pip install -r requirements.txt
python -m nltk.downloader punkt stopwords wordnet omw-1.4   # opcional si usarás NLTK
```

## Ejecución
1. Descarga el dataset desde Kaggle y guárdalo como `spam.csv` en la **raíz del repo** (junto al notebook).
2. Abre y ejecuta `proyecto_spam_end_to_end.ipynb` en Jupyter o Google Colab.
3. (En Colab) ejecuta la celda de instalación para NLTK + gensim.

## Entregable del curso
- Se envia el URL de este repositorio de GitHub.
