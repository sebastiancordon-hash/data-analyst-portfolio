# ConnectaTel: perfil y segmentación de clientes

Análisis de calidad de datos, perfil de uso y segmentación de clientes de una empresa de telecomunicaciones en Latinoamérica (datos hasta 2024).

## Herramientas
Python · pandas · seaborn · matplotlib

## Qué incluye
- Exploración de 3 datasets (planes, usuarios, uso)
- Detección y tratamiento de **sentinels** (`age = -999`, `city = '?'`) y **fechas imposibles** (registros en 2026)
- Análisis de nulos y verificación del patrón MAR en `duration` y `length`
- Agregación del uso por usuario y unión con el perfil del cliente
- Histogramas (comparables entre planes) y boxplots; detección de outliers con IQR
- Segmentación por **nivel de uso** y por **edad**, y comparación de la tasa de baja por segmento
- Resumen ejecutivo con hallazgos y recomendaciones

## Hallazgos principales
- Calidad de datos: 55 edades con sentinel (1.4%), 40 fechas imposibles (1%), 96 ciudades `'?'` y 469 nulas.
- Básico y Premium se comportan casi igual en llamadas, mensajes y minutos, y ambos usan mucho menos de lo que incluyen: solo 17 usuarios Básico superan sus 100 minutos.
- La tasa de baja es parecida entre segmentos (≈ 11–14%), así que el bajo uso no anticipa el churn.
- Recomendación: revisar el diseño de los planes y ofrecer un paquete intermedio a los usuarios Básico que exceden los minutos incluidos.

## Cómo ejecutarlo
Los datos están en la carpeta `data/`. Instala las dependencias (`pip install pandas seaborn matplotlib`) y abre el notebook con Jupyter o Google Colab.

## Archivos
- `ConnectaTel_analisis_clientes.ipynb`
- `data/plans.csv`, `data/users_latam.csv`, `data/usage.csv` — datasets ficticios proporcionados en el bootcamp de Data Analytics de TripleTen (con fines educativos)
