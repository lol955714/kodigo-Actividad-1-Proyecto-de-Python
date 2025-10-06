# Análisis Exploratorio de Datos - Airbnb NYC

## 📊 Descripción del Proyecto

Este proyecto consiste en realizar un análisis exploratorio de datos (EDA) utilizando el conjunto de datos de Airbnb en Nueva York. El objetivo es limpiar, transformar, analizar y visualizar los datos para obtener información significativa sobre precios, tipos de habitaciones, ubicaciones y disponibilidad.

---

## 📁 Estructura del Proyecto

- `AB_NYC_2019.csv`: Conjunto de datos principal (fuente: [Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data))
- `airbnb_nyc_proyecto.ipynb`: Notebook con todo el código del análisis
- `README.md`: Este archivo, con la documentación del proyecto

---

## 🔧 Tecnologías Utilizadas

- Python 3
- Pandas
- Seaborn
- Matplotlib
- Google Colab o Jupyter Notebook `(En entornos locales)`

---

## 🧹 Limpieza y Transformación

- Se eliminaron columnas irrelevantes como `id`, `name`, `host_name` y `last_review`.
- Se rellenaron valores nulos de `reviews_per_month` con 0.
- Se filtraron registros con precios negativos o noches mínimas menores a 1.

---

## 📈 Análisis Exploratorio de Datos (EDA)

- Estadísticas descriptivas de variables numéricas
- Agrupación por vecindarios y tipos de habitación
- Distribución de precios

---

## 📊 Visualizaciones Generadas

1. **Histograma de precios promedio por grupo de vecindario**

2. **Gráfico de pastel con distribución del precio total por vecindario**
---

## 📌 Hallazgos Clave

- 🗺️ **Manhattan** concentra la mayoría de los alojamientos y también presenta los precios más altos.
- 🛏️ El tipo de habitación más común es `Private Room`.
- 💰 Existe una gran variabilidad de precios, con algunos outliers muy altos que afectan la media.

---

## 📚 Conclusiones

Este análisis permite entender cómo se distribuyen los precios y tipos de habitación en distintas zonas de NYC. Es una base sólida para proyectos futuros de predicción de precios, segmentación de clientes o análisis de rentabilidad por zona.

## 🚀 Cómo ejecutar el notebook

1. Abre [Google Colab](https://colab.research.google.com/) o Jupyter Notebook
2. Sube los archivos `AB_NYC_2019.csv` y el `.ipynb`
3. Ejecuta celda por celda
4. Revisa las visualizaciones y resultados al final del notebook

---

## 📎 Créditos

- Fuente de datos: [Kaggle - NYC Airbnb Open Data](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)
- Elaborado por: Kevin Fabricio Rodríguez Hidalgo
