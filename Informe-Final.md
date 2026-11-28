**# 1. Introducción**

Este proyecto desarrolla una aplicación de Inteligencia Artificial orientada al análisis y predicción de la calidad del vino utilizando herramientas de software libre. Se emplearon técnicas de análisis de datos, visualización y aprendizaje automático para explorar la información contenida en un conjunto de datos real.

**# 2. Marco Teórico**

**Pandas**
Pandas es una biblioteca de Python utilizada para la manipulación y análisis de datos mediante estructuras como DataFrames.

**SQLite**

SQLite es un sistema de gestión de bases de datos ligero que permite almacenar información de manera estructurada.

**Matplotlib**

Matplotlib es una biblioteca para la generación de gráficos y visualizaciones de datos.

**Seaborn**

Seaborn complementa a Matplotlib permitiendo generar gráficos estadísticos de forma más sencilla y estética.

**Scikit-Learn**

Scikit-Learn es una biblioteca de aprendizaje automático que ofrece algoritmos de clasificación, regresión y agrupamiento.

**Random Forest**

Random Forest es un algoritmo basado en múltiples árboles de decisión que mejora la precisión mediante votación de resultados.

**3. Descripción del Dataset**

Se utilizó el Wine Quality Dataset.

**Características:**

Dataset en formato CSV.
Información fisicoquímica de vinos.
Variables relacionadas con acidez, alcohol, densidad, pH y sulfatos.
Variable objetivo: calidad del vino.
4. Desarrollo del Proyecto
Carga del dataset CSV mediante Pandas.
Exploración y análisis descriptivo.
Limpieza de registros duplicados.
Generación del dataset final.
Creación de una base de datos SQLite.
Lectura de información desde la base de datos.
Generación de visualizaciones.
Entrenamiento de un modelo Random Forest.
Evaluación mediante Accuracy.

**4.1 Visualizaciones**

Se realizaron las siguientes visualizaciones:

Distribución de la calidad del vino.
Relación entre alcohol y calidad.
Matriz de correlación entre variables.

Estas visualizaciones permitieron identificar patrones importantes dentro del conjunto de datos.

**5. Conclusiones**
* Se integraron exitosamente datos desde un archivo CSV y una base de datos SQLite.
* Pandas permitió realizar el procesamiento y limpieza de datos.
* Matplotlib y Seaborn facilitaron la generación de visualizaciones.
* El algoritmo Random Forest logró una precisión de 65.44%.
* Las herramientas de software libre permiten desarrollar soluciones de Inteligencia Artificial de forma eficiente.

****6. Bibliografía****

* https://pandas.pydata.org
* https://matplotlib.org
* https://seaborn.pydata.org
* https://scikit-learn.org
* https://www.sqlite.org
* https://archive.ics.uci.edu
