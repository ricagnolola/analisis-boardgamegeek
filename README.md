# Análisis de BoardGameGeek (TPI)

Trabajo práctico integrador (UADE) enfocado en el caso de la editorial **ACME** para evaluar qué características de diseño se asocian a una mejor recepción en la comunidad a partir de datos de BoardGameGeek.

## Enlaces
- Notebook en Google Colab: https://colab.research.google.com/drive/1KEiRgRPqzOaPhLr2BblVtSxfOqT7u5Fz?usp=sharing

## Resumen del trabajo
- Integración y limpieza en Python (`pandas`) de tablas de valoraciones y detalles (~21.500 registros finales), manejo de nulos, inconsistencias y valores extremos.
- Segmentación de mercado con **K-Means** (4 perfiles) y visualización con PCA, destacando el segmento **Fantasía/Cartas**.
- Análisis exploratorio sobre mecánicas, creadores, duración, cantidad de jugadores, edad mínima y evolución histórica.
- Comparación de modelos predictivos para `bayes_average` (Regresión Lineal, Árbol de Decisión y baseline).

## Archivos
- `Análisis_de_BoardGameGeek_TPI.ipynb`
