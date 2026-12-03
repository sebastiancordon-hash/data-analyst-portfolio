# NovaRetail+: factores de comportamiento asociados al ingreso anual

Análisis exploratorio (correlacional) de 15,000 clientes de una plataforma de e-commerce latinoamericana, para responder: **¿qué factores del comportamiento del cliente están más asociados al ingreso anual generado?**

## Herramientas
Python · pandas · NumPy · seaborn · matplotlib · SciPy (Pearson, Spearman, punto-biserial, V de Cramér)

## Qué incluye
- Exploración y validación del dataset (tipos de datos, nulos, rangos)
- Heatmap y scatterplots de los pares clave
- Coeficientes de correlación según el tipo de variable
- 4 hallazgos, cada uno con evidencia, interpretación, "qué no podemos afirmar" e implicación de negocio
- Limitaciones y próximos pasos

## Hallazgos principales
- **Compras mensuales ↔ ingreso anual:** asociación muy fuerte (r ≈ 0.97). Es casi mecánica: el ingreso por compra es estable (≈ $30).
- **Visitas ↔ ingreso anual:** asociación moderada (r ≈ 0.34); la conversión de visitas en compras es el eslabón clave.
- **Gasto en publicidad dirigida:** se asocia con las visitas (r ≈ 0.58), pero débilmente con el ingreso (r ≈ 0.20).
- **Membresía premium:** mayor ingreso por compra ($36.7 vs $29.4) y mucho menos abandono (4.4% vs 16.8%), con un número de compras similar.

> Correlación ≠ causalidad: es un análisis exploratorio.

## Cómo ejecutarlo
Los datos están en la carpeta `data/`. Instala las dependencias (`pip install pandas numpy seaborn matplotlib scipy`) y abre el notebook con Jupyter o Google Colab.

## Archivos
- `NovaRetail_comportamiento_clientes.ipynb`
- `data/novaretail_comportamiento_clientes_2024.csv` — dataset proporcionado en el bootcamp de Data Analytics de TripleTen (con fines educativos)
