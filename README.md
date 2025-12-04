# 🏦 Análisis Predictivo para la Conversión de Clientes en una Entidad Bancaria

### 🎯 Objetivo del Proyecto
El objetivo principal es identificar el **perfil del cliente ideal** con mayor probabilidad de suscribirse a un depósito a plazo fijo. 
A través del análisis de datos históricos de campañas de marketing telefónico, buscamos optimizar la estrategia comercial enfocando los esfuerzos en los segmentos más rentables.

### ❓ Pregunta de Negocio
**¿Qué características demográficas y financieras definen a los clientes con mayor potencial de conversión?**

### 🛠️ Tech Stack
* **Lenguaje:** Python 🐍
* **Librerías:** Pandas, Numpy (Manipulación de datos).
* **Visualización:** Matplotlib, Seaborn.
* **Herramientas:** Jupyter Notebook.

### 🔄 Metodología (Pipeline)
El proyecto siguió un flujo de trabajo estructurado de Ciencia de Datos:

1.  **Limpieza de Datos (Data Cleaning):**
    * Corrección de tipos de datos y unificación de variables categóricas.
    * Eliminación de **Outliers lógicos** (ej. edades > 100 años, duraciones negativas).
    * Tratamiento de duplicados y valores nulos.
    * *Resultado:* Dataset depurado de ~45,000 registros.
2.  **Selección de Variables:**
    * Se eliminaron variables coyunturales de la llamada (duración, día, mes) para centrar el análisis puramente en el **perfil del usuario**.
3.  **Análisis Exploratorio (EDA):**
    * Análisis Univariado y Bivariado para detectar correlaciones.
    * Cálculo de tasas de conversión por categoría.

### 📊 Insights y Conclusiones Clave
Tras el análisis, se determinó que las variables más influyentes son: **`poutcome` (resultado anterior), `job`, `balance` y `age`**.

#### 🏆 Perfil del Cliente Ideal
Para maximizar la conversión, la entidad bancaria debe priorizar clientes que cumplan con estas características:
* **Historial:** Haber sido contactado previamente con éxito (`poutcome = success`).
* **Ocupación:** Estudiantes, Jubilados o Desempleados (tienen mayor liquidez o tiempo).
* **Edad:** Segmento joven (18-25 años) o tercera edad.
* **Finanzas:** Saldo en cuenta preferiblemente entre **16k y 20k**.
* **Riesgo:** Clientes sin préstamos de consumo ni hipotecarios activos (`loan` = no, `housing` = no) y sin historial de impago (`default` = no).

### 📂 Estructura del Repositorio
* `/Data`: Contiene el dataset original y el dataset limpio.
* `/Notebooks`:
    * `1_Limpieza_de_Datos.ipynb`: Proceso de ETL y saneamiento.
    * `2_Analisis_Exploratorio.ipynb`: Visualizaciones y hallazgos estadísticos.
* `/Images`: Gráficos generados durante el análisis.

---
*Proyecto realizado como parte de mi portafolio de Análisis de Datos.*
