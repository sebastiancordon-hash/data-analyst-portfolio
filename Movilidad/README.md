# Movilidad urbana y productividad económica en ciudades latinoamericanas

Análisis que combina datos de congestión (TomTom Traffic Index) con indicadores económicos (OECD Cities) para evaluar cómo se relaciona la movilidad urbana con el PIB per cápita y priorizar ciudades para inversión en infraestructura de transporte.

## Herramientas
Python · pandas · NumPy · seaborn · matplotlib · SciPy

## Qué incluye
- Carga y exploración de dos datasets (más de 1 millón de registros de tráfico)
- Limpieza: nombres de columnas (snake_case), fechas, formatos numéricos con comas y separadores de miles
- Agregación de tráfico por ciudad–año y unión INNER con los datos económicos (15 ciudades, 7 países)
- Visualizaciones: boxplot de congestión, histograma de PIB per cápita y gráfico de doble eje
- Correlaciones (Pearson y Spearman) e índice de prioridad exploratorio por ciudad
- Resumen ejecutivo con recomendaciones

## Hallazgos principales
- No hay una relación clara entre PIB per cápita y congestión (correlaciones débiles y no significativas, n = 15).
- **Bogotá** combina el mayor índice de tráfico de las 15 ciudades con un PIB per cápita por debajo de la mediana: es la ciudad prioritaria para inversión en transporte; **Lima** es la segunda candidata.
- El PIB per cápita de Santiago (2,277) parece anómalo y conviene validarlo.

## Datos
El dataset final limpio está en `data/ladb_mobility_economy_2024_clean.csv`. Los datos originales (`tomtom_traffic.csv`, más de 1 millón de filas, y `oecd_city_economy.csv`) no se incluyen: la primera parte del notebook (pasos 1 a 5) los lee de la plataforma del bootcamp, y desde el paso 6 se puede reproducir con el CSV limpio. Datos proporcionados en el bootcamp de Data Analytics de TripleTen (con fines educativos).

## Archivos
- `Movilidad_economia_LATAM.ipynb`
- `data/ladb_mobility_economy_2024_clean.csv`
