# Migración venezolana e integración laboral en América Latina 
# Autor: Rafael Ernesto Orellana Giménez

Proyecto de análisis de datos y visualización en Power BI: integración de fuentes internacionales, modelado relacional, análisis descriptivo comparativo y documentación de los límites de la evidencia.

[GitHub](https://github.com/rorellana-analytics) · [LinkedIn](https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264)

## Stack

- **Visualización y modelado:** Power BI Desktop (modelo tabular, 23 tablas, 42 relaciones, 31 medidas DAX)
- **Preparación de datos:** Power Query, Excel
- **Documentación:** Word, Markdown
- **Control de versiones:** Git/GitHub

## Proyecto: Migración venezolana e integración laboral (7 países receptores)

**Archivo:** `Migracion_laboral_LATAM.pbix` .

**Pregunta:** ¿Cómo cambió la inserción laboral de la población venezolana en los principales países receptores después de implementar programas de regularización, y qué diferencias existen entre países?

**Enfoque:** análisis descriptivo y comparativo. No se atribuye causalidad sin un diseño de identificación adecuado.

**Origen de los datos:** fuentes públicas de organismos internacionales. Para consultar los datos originales, usa estos enlaces:
- **ILOSTAT (OIT):** [base de estadísticas de migración laboral internacional (ILMS)](https://ilostat.ilo.org/databases/ilms/), descargada el 5 de diciembre de 2026. Clasifica por lugar de nacimiento, no por nacionalidad.
- **UN DESA:** [International Migrant Stock 2024](https://www.un.org/development/desa/pd/content/international-migrant-stock), stock de migrantes por país de origen y destino, 1990–2024.
- **R4V:** [Plataforma Regional de Coordinación Interagencial](https://www.r4v.info/es/refugiadosymigrantes), población refugiada y migrante venezolana, con cortes entre 2023 y 2026.
- **BID, OCDE y PNUD (2023):** [¿En qué situación están los migrantes en América Latina y el Caribe?](https://www.undp.org/sites/g/files/zskgke326/files/2023-07/how_do_migrants_fare_in_lac_spa_v07.pdf), sobre situación migratoria, marcos normativos y programas de regularización.

**Datos:** 7 países de destino (Argentina, Brasil, Chile, Colombia, Ecuador, México y Perú) y Venezuela como país de origen. Foco: Argentina, Chile, Colombia y Ecuador. Contexto: Brasil, México y Perú.

**Proceso:**
- Se conservan las 18 tablas del modelo original y se añaden 5 tablas de R4V y BID.
- Las filas con quiebre de serie, fuera de alcance o no comparables se marcan con `uso_análisis` y no se borran.
- Se excluyen los valores anómalos de nativos de Ecuador (2007–2011).
- Se mantienen separadas las cifras de ILOSTAT y de UN DESA, porque miden conceptos distintos.
- Las tablas del modelo pasan 98 pruebas de integridad (claves, duplicados y valores negativos).

## Resumen ejecutivo

El informe de 8 páginas documenta qué se puede y qué no se puede afirmar sobre la integración laboral venezolana con la evidencia disponible. Los datos permiten describir el stock de migrantes, comparar el desempleo y el empleo de extranjeros y nativos, y documentar marcos normativos y programas de regularización. No permiten comparar directamente a venezolanos con nativos en todos los países, ni medir informalidad, ingresos, estabilidad laboral o el efecto de la regularización sobre el empleo.

### Hallazgo 1 · El stock venezolano se concentra en pocos países
Según R4V (noviembre de 2023), Colombia concentra 2.875.743 personas y Perú 1.542.004, seguidos por Brasil (510.499), Ecuador (474.945), Chile (444.423), Argentina (217.742) y México (113.108). UN DESA (2024) ordena los países de forma similar, con Colombia en 2.904.873 y Perú en 1.596.667. Las dos fuentes difieren en cobertura y metodología y no se fusionan en una sola serie.

### Hallazgo 2 · Los datos laborales no son específicos de venezolanos
Los indicadores de desempleo y de empleo sobre población comparan a **todos los nacidos en el extranjero** con los nativos (15–64 años, ambos sexos), no solo a venezolanos. Las cifras de venezolanos empleados (ILOSTAT) se presentan por separado, como volúmenes y no como tasas, con cobertura desigual entre países y años.

### Hallazgo 3 · Los marcos normativos son documentables, pero su efecto no
La matriz BID 2023 cubre cinco criterios en siete países. Seis de siete tienen permisos especiales o amnistías y seis tienen visas humanitarias. Hay siete programas o medidas documentados: dos de Colombia, tres de Ecuador y dos de Perú. La matriz describe las disposiciones, pero no demuestra su implementación, eficacia ni número de beneficiarios.

### Hallazgo 4 · Los hitos no muestran un patrón común
La brecha de desempleo cambió en direcciones distintas tras los hitos de regularización. Se muestran 5 de 8 hitos. Colombia (ETPV) y los dos de Chile se omiten por quiebres de serie o cambio de fuente. Un cambio posterior a un hito no prueba que el hito lo causara.

## Visualizaciones

Haz clic en cada página para ver la captura. Para explorar el modelo completo, descarga el `.pbix` y ábrelo con Power BI Desktop.

1. [Cobertura](imagenes/1_Cobertura.png)
2. [Stock venezolanos](imagenes/2_Stock_venezolanos.png)
3. [Venezolanos empleados](imagenes/3_Venezolanos_empleados.png)
4. [Desempleo extranjeros y nativos](imagenes/4_Desempleo_extranjeros_y_nativos.png)
5. [Empleo sobre población](imagenes/5_Empleo_sobre_poblacion.png)
6. [Hitos](imagenes/6_Hitos.png)
7. [Regularización y situación migratoria](imagenes/7_Regularizacion_y_situacion_migratoria.png)
8. [Marcos normativos y regularización](imagenes/8_Marcos_normativos_y_regularizacion.png)
9. [Síntesis ejecutiva](imagenes/9_Sintesis_ejecutiva.png)

## Limitaciones

- **Sin desagregación por nacionalidad.** Muchas fuentes agrupan a todos los extranjeros. Se puede comparar extranjeros con nativos, pero no siempre venezolanos con nativos.
- **Fuentes no equivalentes.** ILOSTAT, UN DESA, R4V y BID usan períodos, definiciones y metodologías distintas. Los indicadores no son sumables ni homogéneos.
- **Cobertura desigual.** No todos los países tienen datos en los mismos años. La ausencia de dato no equivale a cero.
- **Chile.** Quiebre de serie en 2020 (censo 2017, encuesta desde 2020), sin datos de 2018 y 2019.
- **Ecuador.** ILOSTAT solo da el total de extranjeros entre 2021 y 2024, no venezolanos.
- **Categorías solapadas.** Las situaciones migratorias de R4V en Colombia (regular, PPT emitidos, ETPV, irregular) pueden solaparse y no deben sumarse.
- **Estimaciones, no censos.** Las cifras BID/OCDE/PNUD de 2021 son estimaciones. En Brasil y Argentina no se publicó estimación de irregularidad.
- **Sin seguimiento individual.** No se puede reconstruir la trayectoria migratoria y laboral de las mismas personas.
- **Preguntas sin respuesta.** Informalidad, ingresos, estabilidad laboral, diferencias por sexo en venezolanos y efecto causal de la regularización no pueden responderse con estos datos.

**Uso:** descarga el `.pbix` y ábrelo con Power BI Desktop. Los datos originales no están en este repositorio: para consultarlos, usa los enlaces de «Origen de los datos». El Excel de la carpeta `datos/` documenta el modelo, el diccionario y el linaje de cada tabla.

## 📂 Estructura
├── datos/ # Informe de Power BI (.pbix)
├── docs/ # Modelo de datos en Excel (diccionario, pruebas, linaje)
├── imagenes/ # Informe ejecutivo, Matriz de cobertura analítica y estructura del modelo (Word)
├── powerbi/ # Capturas del informe
├── .gitignore # Archivos que Git ignora
├── LICENSE # MIT (aplica al código y a la documentación, no a los datos)
└── README.md # Documentación

Los datos pertenecen a sus fuentes (ILOSTAT/OIT, UN DESA, R4V, BID/OCDE/PNUD) y están sujetos a sus propias condiciones de uso.


