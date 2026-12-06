# Detección de spam en correos electrónicos

Proyecto de clasificación del Máster de FP en Inteligencia Artificial y Big Data.

**Autores:** Daniel Meléndez Loreto y Guille [apellidos].

## Qué hay en este repositorio

| Fichero | Contenido |
|---|---|
| `deteccion_spam.ipynb` | Cuaderno con todo el proyecto: obtención de datos, descripción, exploración, objetivo, preparación del texto, modelos, rendimiento y conclusiones |
| `presentacion.pdf` | Presentación para la exposición en clase |
| `presentacion_con_notas.pdf` | La misma presentación con las notas del orador |
| `README.md` | Este documento |

## Dataset

*SpamAssassin public corpus* (Apache SpamAssassin): 6.047 correos reales de 2002-2005, con cabeceras, HTML y adjuntos tal como llegaron, etiquetados como spam o legítimos.

* Descarga: <https://spamassassin.apache.org/old/publiccorpus/>
* Descripción: <https://spamassassin.apache.org/old/publiccorpus/readme.html>

Los datos no se suben al repositorio: el cuaderno los descarga de la web oficial al ejecutarse.

## Cómo ejecutarlo

Abrir `deteccion_spam.ipynb` en Google Colab y ejecutar todas las celdas (*Entorno de ejecución → Ejecutar todo*). En Colab guarda los datos en Google Drive (`MyDrive/proyecto_spam/datos`); fuera de Colab, en una carpeta local `proyecto_spam/datos`.

Librerías: pandas, numpy, matplotlib, NLTK y scikit-learn.

## Resumen del proceso

1. Lectura de los correos originales con el módulo `email` de Python: asunto y cuerpo, sin etiquetas HTML ni adjuntos.
2. Procesado del texto: minúsculas, sustitución de URL, emails, números y `$` por palabras comodín, tokenización y eliminación de signos de puntuación con expresiones regulares, eliminación de *stopwords* y *stemming* (NLTK).
3. Bolsa de palabras y TF-IDF (scikit-learn).
4. Comparación de modelos clásicos con validación cruzada (Naive Bayes, regresión logística, SVM lineal, random forest) y ajuste de hiperparámetros con `GridSearchCV`.
5. Evaluación final en un conjunto de prueba reservado (20 %, 1.187 correos).

## Resultados

| | Exactitud | Precisión (spam) | Recall (spam) | F1 (spam) |
|---|---|---|---|---|
| Línea base (siempre «legítimo») | 0,693 | 0 | 0 | 0 |
| **SVM lineal, TF-IDF de palabras y parejas, C = 10** | **0,984** | **0,975** | **0,973** | **0,974** |

* F1 en validación cruzada (5 partes): 0,975, igual que en la prueba.
* 9 falsos positivos, todos de `hard_ham` (boletines comerciales legítimos), y 10 falsos negativos.
* Al quitar los pies de las listas de correo, el F1 apenas cambia (0,975 → 0,973): el modelo decide por el contenido.
* Limitaciones: correos de 2002-2005, en inglés y sobre todo de listas técnicas; no se leen imágenes ni adjuntos.

## Bibliografía

Ver el apartado 8 del cuaderno.
