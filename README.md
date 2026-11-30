# Eficiencia de la atención ciudadana en las sedes comunales de CABA

**Proyecto final integrador de Data Analyst**  
Autora: Ivana Paola Benítez  
Período: enero de 2023 – junio de 2026

## Objetivo

Evaluar la gestión de reclamos ciudadanos en cinco comunas de la Ciudad Autónoma de Buenos Aires (4, 8, 9, 13 y 14), identificar diferencias de desempeño, analizar la evolución de la demanda y proponer mejoras respaldadas por los datos.

## Herramientas

- Python y Pandas: integración, limpieza, validación y análisis exploratorio.
- Jupyter Notebook y Visual Studio Code: documentación y ejecución del análisis.
- Power Query: importación y ajuste de tipos de datos.
- Power BI y DAX: indicadores y visualizaciones interactivas.

## Metodología

1. Integración de cinco archivos CSV y un catálogo de trámites en JSON.
2. Depuración de duplicados, normalización de fechas y canales de ingreso.
3. Aplicación de las reglas del Manual de Procedimientos para determinar competencias, plazos y vencimientos.
4. Validación de la calidad de los datos y exclusión de casos no evaluables en las métricas afectadas.
5. Análisis por comuna, categoría, período, prioridad y canal de ingreso.
6. Construcción y validación del dashboard contrastando sus indicadores con los resultados de Python.

Se pasó de 200.000 registros originales a 199.500 reclamos con identificadores únicos. La base procesada cuenta con 37 columnas.

## Resultados principales

| Indicador | Resultado |
|---|---:|
| Reclamos totales | 199.500 |
| Resueltos | 139.305 |
| Derivados | 54.073 |
| Abiertos | 6.122 |
| Cumplimiento de resolución | 58,28 % |
| Cumplimiento de derivación | 84,82 % |
| Tiempo promedio de resolución | 8,08 días |
| Tiempo promedio de derivación | 2,16 días |
| Abiertos vencidos | 4.802 |
| Abiertos evaluables vencidos | 78,67 % |
| Antigüedad promedio de abiertos | 121,39 días |

### Hallazgos

- El cumplimiento de resolución presenta una brecha de 26,54 puntos porcentuales respecto de la derivación.
- La comuna 9 registra el menor cumplimiento de resolución (48,46 %) y la comuna 14 el mayor (66,72 %).
- La demanda registrada creció un 49,64 % en el primer semestre de 2026 frente al mismo período de 2025.
- Arbolado urbano y alumbrado público concentran el mayor volumen de reclamos.
- Veredas presenta un tiempo promedio de resolución de 10,28 días.

## Dashboard

El informe interactivo de Power BI contiene cuatro páginas:

1. **Resumen Ejecutivo:** indicadores generales y evolución de reclamos.
2. **Eficiencia Operativa:** cumplimiento y tiempos de atención.
3. **Demanda Ciudadana:** categorías, canales, prioridades y comparación de primeros semestres.
4. **Reclamos Pendientes y Vencidos:** vencimientos, antigüedad y distribución por comuna y categoría.

Las páginas incluyen filtros de comuna y año.

## Recomendaciones

- Revisar el circuito de resolución, especialmente en Veredas y en las comunas con menor cumplimiento.
- Priorizar los reclamos abiertos según vencimiento, urgencia y antigüedad.
- Analizar la distribución del crecimiento de la demanda antes de reasignar recursos.
- Reforzar los controles de calidad en fechas y códigos de trámites.

## Archivos del proyecto

| Archivo de trabajo | Descripción |
|---|---|
| `analisis_atencion_ciudadana.ipynb` | Notebook de procesamiento y análisis |
| `reclamos_procesados.zip` | Base depurada y comprimida. Descomprimir para obtener el archivo CSV original. |
| `analisis_atencion_ciudadana.pbix` | Dashboard interactivo |
| `Informe_Tecnico_Atencion_Ciudadana.docx` | Metodología, resultados y recomendaciones |

## Alcance y limitaciones

El análisis corresponde a un caso académico basado en el material facilitado por el curso. Los resultados describen cinco comunas y no representan necesariamente a toda CABA. Las tasas se calculan sobre registros evaluables; los valores faltantes no se consideran incumplimientos. Una derivación no equivale a una resolución. Los vencimientos se evalúan al 30 de junio de 2026. Las diferencias observadas no demuestran por sí mismas relaciones causales.
