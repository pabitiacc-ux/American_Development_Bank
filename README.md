Movilidad Urbana y Productividad Económica Global

📋 Descripción del Proyecto

Como parte del equipo de analítica de datos del American Development Bank, este proyecto evalúa la relación entre la eficiencia de la movilidad urbana (niveles de congestión, tiempos de viaje y retrasos) y el desempeño económico (PIB per cápita, tasa de desempleo) en las principales metrópolis del mundo durante el año 2024.

El propósito estratégico del análisis es identificar qué ciudades presentan mayores cuellos de botella en su infraestructura vial frente a su productividad, brindando evidencia cuantitativa para priorizar inversiones en transporte urbano que impulsen el desarrollo económico y el bienestar ciudadano.

🗂️ Fuentes de Datos

Para este estudio se integraron dos fuentes reales de datos internacionales correspondientes al periodo 2024:
tomtom_traffic.csv (TomTom Traffic Index): Registros en tiempo real sobre congestión vehicular y tiempos de traslado por ciudad.
Variables clave: Country (ISO-3), City, UpdateTimeUTC, TrafficIndexLive (0–100), JamsDelay (minutos), JamsLengthInKms, JamsCount, TravelTimeLivePer10KmsMins, TravelTimeHistoricPer10KmsMins, MinsDelay.
oecd_city_economy.csv (OECD Cities): Indicadores macroeconómicos, demográficos y ambientales recopilados por la Organización para la Cooperación y el Desarrollo Económicos.
Variables clave: Year, City, Country, City GDP/capita (USD), Unemployment %, PM2.5 (μg/m³), Population (M).

⚙️ Metodología y Flujo de Trabajo
El desarrollo del análisis se documentó paso a paso en un entorno de Jupyter Notebook siguiendo una arquitectura de datos estructurada:
Carga y Exploración Inicial: Inspección de dimensiones, tipos de datos, valores nulos y cardinalidad de ambos datasets.
Limpieza y Estandarización: Normalización de nombres de columnas, homologación de cadenas de texto en nombres de ciudades/países para garantizar integridad referencial y conversión de formatos de fecha (datetime).
Filtrado Temporal: Extracción del año a partir de marcas de tiempo UTC y aislamiento de registros correspondientes exclusivamente al año 2024.
Agregación de Datos (Granularidad Ciudad-Año): Consolidación de los múltiples registros diarios de tráfico de TomTom mediante métricas promedio por ciudad, resolviendo la cardinalidad muchos-a-uno antes del cruce.
Integración de Datasets (Merge): Unión de la tabla agregada de movilidad con los indicadores económicos de la OECD, generando una vista única por ciudad.

Análisis Exploratorio y Visualización (EDA): Creación de matrices de correlación, gráficos de dispersión y comparativas multidimensionales para detectar patrones entre congestión, contaminación (PM2.5), desempleo y PIB per cápita.

Exportación y Reporte: Generación de un dataset final depurado en formato .csv listo para consumo en herramientas de BI y redacción de recomendaciones ejecutivas.

🛠️ Stack Tecnológico

Lenguaje: Python 3

Manipulación y Limpieza de Datos: pandas, numpy

Visualización de Datos: matplotlib, seaborn

Entorno de Desarrollo: Jupyter Notebook

