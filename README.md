# Proyecto de análisis y machine learning de Sephora

Este proyecto realiza un análisis en profundidad y desarrollo de modelos de aprendizaje automático sobre el catálogo de productos y reseñas de la marca Sephora. El objetivo principal es explorar el comportamiento del consumidor, las ventas estimadas de productos y marcas, la evolución temporal de las reseñas (usadas como proxy de ventas), los factores de machine learning que influyen en el volumen de compras y el análisis del sentimiento expresado en el texto de las opiniones.

## Estructura del proyecto

El proyecto está compuesto por cinco cuadernos de Jupyter ordenados de manera lógica:

1. **[01_descripcion_productos.ipynb](file:///c:/Users/Ruth/Desktop/PROGRAMACION/PROYECTOS/Proyecto%20ML%20Sephora/01_descripcion_productos.ipynb)**: exploración inicial del catálogo de productos y reseñas. Se analizan distribuciones de calificaciones (*ratings*), precios, favoritos (*loves*), marcas, categorías y se realiza una primera estimación del volumen de ventas e ingresos empleando la cantidad de reseñas como indicador aproximado de compras verificadas.
2. **[02_serie_temporal.ipynb](file:///c:/Users/Ruth/Desktop/PROGRAMACION/PROYECTOS/Proyecto%20ML%20Sephora/02_serie_temporal.ipynb)**: análisis temporal de las compras. Estudia la evolución de las reseñas por año, mes y día de la semana, aplicando descomposición STL (*Seasonal-Trend decomposition using LOESS*) para separar tendencia, estacionalidad y residuos, y detecta picos y valles de ventas globales y por categorías.
3. **[03_machine_learning_features.ipynb](file:///c:/Users/Ruth/Desktop/PROGRAMACION/PROYECTOS/Proyecto%20ML%20Sephora/03_machine_learning_features.ipynb)**: modelado predictivo para identificar qué características de un producto (numéricas, categóricas y etiquetas binarias o *highlights*) tienen mayor peso en la cantidad de compras. Compara el rendimiento de algoritmos como Random Forest, HistGradient Boosting Regressor y Ridge Regression, y calcula la importancia de permutación de las variables.
4. **[04_analisis_marcas.ipynb](file:///c:/Users/Ruth/Desktop/PROGRAMACION/PROYECTOS/Proyecto%20ML%20Sephora/04_analisis_marcas.ipynb)**: estudio exhaustivo del rendimiento comercial y de popularidad de las más de 300 marcas presentes en Sephora. Permite segmentar las marcas en cuadrantes de rentabilidad (según precio y volumen) y analizar su nivel de especialización en las categorías principales.
5. **[05_nlp_sentimiento.ipynb](file:///c:/Users/Ruth/Desktop/PROGRAMACION/PROYECTOS/Proyecto%20ML%20Sephora/05_nlp_sentimiento.ipynb)**: procesamiento de lenguaje natural (NLP) sobre más de 1.1 millones de reseñas de usuarios. Aplica el modelo léxico VADER para puntuar el sentimiento de las críticas en inglés, valida su concordancia con las calificaciones numéricas, extrae bigramas y n-gramas más frecuentes por tipo de sentimiento y analiza opiniones según perfiles de tipo y tono de piel del cliente.

## Requisitos y datos

Los conjuntos de datos originales deben ubicarse dentro de una carpeta llamada `Data/` en la raíz del proyecto. Estos archivos no están incluidos en el repositorio debido a que superan los límites de tamaño permitidos por GitHub:

* `product_info.csv`: contiene el catálogo general de productos de Sephora.
* `reviews_0-250.csv`, `reviews_250-500.csv`, `reviews_500-750.csv`, `reviews_750-1250.csv`, `reviews_1250-end.csv`: archivos divididos que contienen las reseñas de los productos.

Las principales dependencias del proyecto de Python utilizadas son:
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn`
* `statsmodels`
* `scipy`
* `nltk`
* `vaderSentiment`
* `wordcloud`
