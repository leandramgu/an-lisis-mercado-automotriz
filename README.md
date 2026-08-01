# an-lisis-mercado-automotriz
Análisis del mercado de vehículos: Limpieza de datos en Python, modelado dimensional (modelo estrella) y dashboard interactivo en Power BI.
# Análisis de Mercado Automotriz: Limpieza, Modelado y Visualización

##  Descripción del Proyecto
Este proyecto analiza un conjunto de datos de vehículos con el objetivo de identificar patrones de rendimiento, características clave y distribución del mercado. Se aplicó un flujo completo de datos: desde la extracción y limpieza en Python hasta el modelado dimensional en estrella y la creación de medidas DAX y un dashboard interactivo en Power BI.

---

## Herramientas Utilizadas
- **Python (Pandas, NumPy):** Limpieza de datos, tratamiento de nulos, eliminación de duplicados y análisis exploratorio (EDA).
- **Power Query:** Transformación adicional e ingesta al modelo de datos.
- **Power BI (DAX):** Modelado multidimensional (Esquema Estrella), creación de medidas/KPIs y diseño del panel interactivo.

---

## Modelo de Datos (Diagrama Estrella)
Para optimizar el rendimiento y facilitar el análisis analítico en Power BI, se estructuró un **Modelo en Estrella**:
- **Tabla de Hechos (Fact_EV_Vheicles):** (métricas Electric_Range, Model_Year).
- **Tablas de Dimensiones (Dim_Date):** `Dim_Make`, `Dim_Location`.

![Diagrama Estrella](IMG/diagramaEstrella.png) 

---

## Proceso de Limpieza y Transformación (Python)
1.El dataset original contaba con **289,564 registros y 16 columnas**. El proceso de ETL (Extracción, Transformación y Carga) se desarrolló en **Python (Pandas & NumPy)** mediante un Jupyter Notebook, estructurado en las siguientes etapas:

### 1. Selección y Filtrado de Variables
Para optimizar el rendimiento del análisis y enfocar los dashboards en la estrategia del proyecto, se seleccionaron **10 columnas relevantes** y se descartaron metadatos secundarios (como IDs administrativos de servicios eléctricos o códigos de distrito de ley):
* **Identificación del Vehículo:** `VIN (1-10)`
* **Atributos del Vehículo:** `Model Year`, `Make`, `Model`, `Electric Vehicle Type`, `Electric Range`
* **Ubicación Geográfica:** `County`, `City`, `State`, `Postal Code`

### 2. Tratamiento de Valores Nulos (Data Imputation)
Se realizó una inspección de valores ausentes (`df.isnull().sum()`) y se imputaron los faltantes de forma lógica:
* **Ubicación (`County`, `City`):** Se reemplazaron 9 registros nulos con la etiqueta `'Desconocido'` para evitar pérdidas de datos geográficos.
* **Código Postal (`Postal Code`):** Se imputaron los nulos con `0`.
* **Autonomía Eléctrica (`Electric Range`):** Se imputaron 10 registros nulos con el valor `0` para mantener la consistencia numérica.

### 3. Estandarización y Formato
* Se forzó el tipo de dato de `Model Year` a entero (`int`) para asegurar que el año de fabricación no incluyera decimales innecesarios.

### 4. Ingeniería de Características (Feature Engineering)
Se crearon dos nuevas columnas categóricas para facilitar la segmentación y creación de visualizaciones interactivas en Power BI:

1. **`EV_Category` (Simplificación de Tecnología):**
   * Se aplicó una regla condicional (`np.where`) sobre la columna `Electric Vehicle Type`.
   * **Categorías:** 
     * `'BEV (100% Eléctrico)'` si contenía la cadena "Battery Electric".
     * `'PHEV (Híbrido Enchufable)'` para el resto de los casos.

2. **`Range Group` (Agrupación de Autonomía):**
   * Se diseñó una función personalizada para categorizar el alcance de batería (`Electric Range`):
     * `0 millas` ➔ `'Sin Registro / 0 Millas'`
     * `< 100 millas` ➔ `'Baja (<100 millas)'`
     * `100 - 199 millas` ➔ `'Media (100 - 199 millas)'`
     * `>= 200 millas` ➔ `'Alta (>200 millas)'`

### 5. Exportación de Datos Limpios
* El conjunto de datos transformado se exportó a un archivo comprimido y estandarizado `Proyecto1Vehiculos.csv` (sin índices explícitos), listo para consumirse de forma eficiente en Power BI.

---

## Dashboard Interactivo (Power BI)
A continuación se presenta el informe final interactivo diseñado para la toma de decisiones:

![Vista Principal Dashboard](IMG/Cars.gif) 

---

## Principales Hallazgos (Insights)
###  1. Composición de la Flota y Predominio Tecnológico
* **Dominio de Eléctricos Puros (BEV):** El **75.73%** (877 vehículos) del parque analizado corresponde a vehículos 100% eléctricos (BEV), frente a un **24.27%** (281 vehículos) de híbridos enchufables (PHEV), sobre un total de **1,158 vehículos**.
* **Liderazgo Abrumador de Tesla:** Tesla encabeza el mercado con **511 unidades**, superando por más de un 500% a sus competidores más cercanos en el Top 5: Chevrolet (80), Toyota (73), Nissan (71) y Ford (68). Los modelos `MODEL Y` (234 unidades) y `MODEL 3` (200 unidades) son los más populares del conjunto de datos.

###  2. Tendencia Temporal y Autonomía
* **Pico de Adopción (2022-2023):** El crecimiento en la adopción de estos vehículos muestra un pico histórico importante en los años 2022 y 2023 (superando las 200 unidades registradas por año), evidenciando una aceleración drástica en la transición hacia la movilidad eléctrica en años recientes.
* **Métricas de Autonomía:** La autonomía promedio general registrada es de **52 millas**, alcanzando un máximo de **330 millas**.
* **Marcas Líderes en Autonomía Promedio:** Aunque Tesla domina en volumen, marcas como **Jaguar (234 mi)**, **Audi (207 mi)** y **Chevrolet (186 mi)** lideran el Top 10 en cuanto al mayor promedio de autonomía por vehículo.

###  3. Distribución Geográfica
* **Distribución Global:** El dataset abarca una dispersión de **847 ciudades**, concentrando la mayor densidad de vehículos en América del Norte, con presencia identificada en puntos de Europa, Asia y América del Sur.
---

## Cómo Ejecutar este Proyecto
1. Clona el repositorio.
2. Abre el notebook `.ipynb` en Jupyter Notebook o Google Colab para revisar el proceso de limpieza en Python.
3. Abre el archivo `.pbix` en Power BI Desktop para interactuar con las visualizaciones y el modelo estrella.
