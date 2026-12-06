<div align="center">

# 📧 Detección de spam en correos electrónicos

**Un clasificador hecho desde los correos originales, con modelos clásicos y sin redes neuronales**

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DanielML84/deteccion-spam/blob/main/deteccion_spam.ipynb)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-SVM%20lineal-F7931E?logo=scikitlearn&logoColor=white)
![Exactitud](https://img.shields.io/badge/exactitud-98,4%20%25-2EA44F)
![F1](https://img.shields.io/badge/F1%20(spam)-0,974-D1495B)

Proyecto de clasificación del **Máster de FP en Inteligencia Artificial y Big Data**
por [Daniel Meléndez Loreto](https://github.com/DanielML84) y [Guille Redondo Camacho](https://github.com/guilleodev)

</div>

---

## 🎯 En una frase

Dado el texto de un correo (asunto y cuerpo), decidir si es **spam** o **legítimo**. Partimos de 6.046 correos reales tal como llegaron (cabeceras, HTML y adjuntos incluidos) y hacemos nosotros todo el procesado del texto.

```mermaid
flowchart LR
    A["Correos originales<br/>6.046"] --> B["Asunto y cuerpo"]
    B --> C["Limpieza, stopwords<br/>y stemming"]
    C --> D["TF-IDF<br/>palabras y parejas"]
    D --> E["SVM lineal"]
    E --> F["Spam / Legítimo"]
```

## 📊 Resultados

Evaluación en **1.187 correos de prueba** que el modelo no había visto (20 % de los datos, reparto estratificado):

| Modelo | Exactitud | Precisión (spam) | Recall (spam) | F1 (spam) |
|---|:---:|:---:|:---:|:---:|
| Línea base (siempre «legítimo») | 0,693 | 0 | 0 | 0 |
| **SVM lineal** · TF-IDF de palabras y parejas · `C = 10` | **0,984** | **0,975** | **0,973** | **0,974** |

Matriz de confusión en la prueba:

| | Dice legítimo | Dice spam |
|---|:---:|:---:|
| **Es legítimo** | 814 | 9 |
| **Es spam** | 10 | 354 |

- Los **9 falsos positivos** (el error más grave) salen todos de `hard_ham`: boletines comerciales legítimos que por su texto parecen publicidad.
- El F1 en validación cruzada (0,975) coincide con el de la prueba, así que el modelo generaliza bien.

## 🗂️ Dataset

**SpamAssassin public corpus** (Apache SpamAssassin): 6.047 correos reales de 2002-2005, guardados tal como llegaron y etiquetados como spam o legítimos.

- Descarga: <https://spamassassin.apache.org/old/publiccorpus/>
- Descripción: <https://spamassassin.apache.org/old/publiccorpus/readme.html>

Los datos **no se suben al repositorio**: el cuaderno los descarga de la web oficial al ejecutarse.

## ▶️ Cómo ejecutarlo

1. Pulsa el botón **Abrir en Colab** de arriba, o abre `deteccion_spam.ipynb` en Google Colab.
2. *Entorno de ejecución → Ejecutar todo*.

Los datos se descargan en la carpeta `proyecto_spam/datos` (en Colab, en cada sesión) y no se vuelven a bajar si ya están.
Librerías: `pandas`, `numpy`, `matplotlib`, `nltk` y `scikit-learn`.

## 🔬 Qué hace el cuaderno

| Paso | Qué se hace |
|---|---|
| **1. Obtención** | Descarga y lectura de los correos originales con el módulo `email` de Python |
| **2. Descripción** | Atributos, reparto de clases y eliminación de 115 duplicados (quedan 5.931 correos, 30,7 % de spam) |
| **3. Exploración** | Exclamaciones, dólares, mayúsculas y HTML por clase; palabras más frecuentes |
| **4. Objetivo** | Clasificación binaria supervisada; el falso positivo es el error más grave |
| **5. Preparación** | Minúsculas, palabras comodín para URL, emails, números y `$`, tokenización, *stopwords* y *stemming* (NLTK), reparto 80/20 |
| **6. Modelos** | TF-IDF; Naive Bayes, regresión logística y SVM lineal con validación cruzada; ajuste de la SVM con `GridSearchCV`; análisis de errores |
| **7. Conclusiones** | Resultados, limitaciones y mejoras |
| **8. Bibliografía** | Fuentes y documentación consultada |

## ⚠️ Limitaciones

- Correos de **2002 a 2005, en inglés** y sobre todo de listas de correo técnicas: el spam actual (*phishing*, estafas, mensajes generados con IA) es distinto.
- Solo se lee el texto: **no se ven imágenes ni adjuntos**.

## 📁 Contenido del repositorio

```text
deteccion-spam/
├── deteccion_spam.ipynb   # Cuaderno con todo el proyecto
├── presentacion.pdf       # Presentación para la exposición en clase
└── README.md              # Este documento
```

## 📚 Bibliografía

La bibliografía completa está en el apartado 8 del cuaderno.
