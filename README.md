# mzLab

Repositorio de juguete: cuadernos de pruebas de metabolómica por LC-MS, en Jupyter con kernel de R. Recorren un conjunto de datos público de principio a fin: de los archivos brutos a la estadística, la anotación y la integración de dos estudios de las mismas muestras.

## Datos

Curso diurno de *Synechocystis* sp. PCC 6803 (Werner et al. 2019, doi:10.1111/tpj.14320): 24 tiempos a lo largo de un ciclo de luz y oscuridad, tres réplicas por tiempo, 72 muestras. Están en Metabolomics Workbench, estudios ST001195 a ST001199. Aquí se usan dos:

| Estudio | Qué es | Punto de partida |
|---|---|---|
| ST001199 | LC-MS no dirigida de la fase no polar (lípidos y pigmentos), Q-TOF | Archivos brutos (CDF) |
| ST001198 | LC-MS/MS dirigida de la fase polar, 137 metabolitos con nombre | Tabla de los autores |

Los datos se guardan en `datos/`, que no se sube al repositorio.

## Resultados

**ST001199, lípidos (cuadernos 01 a 12)**

- De 13 182 features quedan 2435 fiables tras el control de calidad, agrupadas en 1153 compuestos sin contaminantes probables.
- 407 compuestos (35 %) tienen ritmo de 24 h; en los contaminantes probables, usados como control negativo, el 12 %.
- 152 compuestos tienen un candidato por masa exacta. 81 son fiables (varios aductos o tiempo de retención coherente) y 71 se apoyan solo en la masa. Entre los MGDG fiables son rítmicos el 67 %.
- La hora de una muestra se predice a partir de su perfil con un error mediano de 0,76 h; con las horas barajadas, 3,67 h.

**ST001198, metabolitos polares (cuadernos 13 a 15 y 18)**

- 69 de los 137 metabolitos pasan los filtros. 61 (88 %) tienen ritmo de 24 h en la escala relativa y 65 (94 %) por célula.
- El 32 % cambia en la primera media hora de luz. 38 metabolitos saltan al amanecer y 13 al anochecer, sobre todo aminoácidos.

**Los dos juntos (cuadernos 16 y 17)**

- Las clases se ordenan a lo largo del día: lípidos de membrana y aminoácidos por la mañana, azúcares al anochecer, cofactores y nucleótidos de noche.
- 68 parejas lípido-metabolito varían juntas entre réplicas más allá de la hora; ninguna de 500 permutaciones llega a esa cifra. Casi todas son una sola asociación entre 15 lípidos sin identificar y seis azúcares fosfato.

## Limitaciones

- **Un solo ciclo.** La hora del día y el tiempo transcurrido en el experimento no se pueden separar.
- **Las anotaciones son fórmulas compatibles, no identificaciones.** No se usan los espectros de fragmentación y la lista de candidatos está escrita a mano. Ningún DGDG ni pigmento pasa de coincidencia de masa.
- **Deriva sin corregir en ST001198.** No se conoce el orden de inyección.
- **Escala por célula.** Los autores dan los datos divididos por el número de células, que no está disponible; los resultados se dan también en escala relativa.
- **La asociación entre lípidos y azúcares fosfato puede ser técnica** (reparto entre las dos fases de la extracción). Los lípidos implicados no tienen identidad.

## Cuadernos

Se ejecutan en orden; cada uno lee lo que guardan los anteriores.

| Cuaderno | Qué hace | Resultado |
|---|---|---|
| `01_diseno_ST001199.ipynb` | Baja la ficha del estudio, construye la hoja de muestras y comprueba el diseño | 83 inyecciones (70 muestras, 13 QC), 24 tiempos |
| `02_brutos_ST001199.ipynb` | Inventario de los CDF, búsqueda de la correspondencia archivo-muestra y primer vistazo a las tres funciones de una inyección | 85 inyecciones, tres funciones, centroide; la muestra va en `experiment_title` |
| `03_inyecciones_ST001199.ipynb` | Hoja de inyecciones: une archivo, muestra, hora y tiempo; revisa repetidos, muestras 68-69 y aleatorización | 85 inyecciones (72 muestras, 13 QC); tiempo 0 = 07:00 |
| `04_primer_vistazo_ST001199.ipynb` | Lee con `Spectra` la función 01 de 6 muestras y 3 QC; mide ancho de pico, dispersión de m/z y deriva en iones de referencia | Picos de 5 a 22 s en la base, dispersión de m/z de 2,6 ppm, sin deriva apreciable |
| `05_centwave_ST001199.ipynb` | Detección de picos con centWave en las mismas 9 inyecciones y comprobación frente a los iones de referencia | 60 163 picos, iones de referencia 90 de 90, 6 min |
| `06_picos_85_ST001199.ipynb` | centWave en las 85 inyecciones, fusión de picos partidos, picos y señal de los QC a lo largo de la secuencia | 506 702 picos en 63 min; iones de referencia en 85 de 85; los QC pierden un 15 % de señal |
| `07_features_ST001199.ipynb` | Alineamiento con los QC, correspondencia entre inyecciones y relleno de huecos: primera matriz de features | 13 182 features x 85 inyecciones; huecos del 65 % al 1,7 % tras el relleno |
| `08_control_calidad_ST001199.ipynb` | Filtro de presencia en los QC, corrección de la deriva solo donde mejora (recta o LOESS, evaluadas dejando un QC fuera) y filtro de CV | 13 182 → 2870 → 2435 features; se corrigen 980 (574 LOESS, 406 recta) |
| `09_limpieza_ST001199.ipynb` | Contaminantes probables (series de siliconas, masas conocidas) y agrupación de isótopos, aductos y dímeros en compuestos | 2435 features → 1331 compuestos → 1153 sin contaminantes probables |
| `10_ciclo_ST001199.ipynb` | Señal por muestra, normalización, PCA, compuestos que cambian (ANOVA) y que oscilan (cosinor), hora del máximo; contaminantes como control negativo | 407 de 1153 compuestos con ritmo de 24 h (35 %); 12 % en los contaminantes probables |
| `11_anotacion_ST001199.ipynb` | Anotación por masa exacta frente a lípidos de membrana, pigmentos y quinonas esperados, con tres niveles de confianza (varios aductos, coherente con la elución, solo masa) y marca de composición esperada | 152 compuestos con candidato; 6 apoyados por dos aductos, 75 coherentes con la elución y 71 solo por masa; ningún DGDG pasa la prueba de elución; el 67 % de los MGDG fiables son rítmicos |
| `12_predecir_hora_ST001199.ipynb` | Predicción de la hora con regresión ridge, validada con réplica excluida y con tiempo excluido, y tres controles | Error mediano de 0,76 h (réplica excluida) y 0,81 h (tiempo excluido); 3,67 h con las horas barajadas |
| `13_proyecto_PR000807.ipynb` | Baja las fichas de los otros cuatro estudios del proyecto (ST001195 a ST001198) y compara técnica, muestras y tiempos | Cinco fichas; tres estudios por GC-MS y dos por LC-MS; ST001198 trae 137 metabolitos con nombre; los tiempos coinciden (ST001195, desplazados 3 h) |
| `14_tabla_ST001198.ipynb` | ST001198 (LC-MS/MS dirigida de la fase polar): lee la tabla de los autores y revisa tiempos, huecos, repetibilidad en los QC, metabolitos no independientes y factor común | 137 metabolitos, 72 muestras y 13 QC; CV mediano del 21 % en los QC; cuatro familias de metabolitos no independientes |
| `15_ciclo_ST001198.ipynb` | ST001198: prueba si se puede corregir la deriva, separa el factor común y busca ritmos de 24 h en dos escalas (por célula y relativa), con resumen por clase de metabolito | 69 metabolitos analizados; 61 (88 %) con ritmo de 24 h en la escala relativa y 65 (94 %) por célula; la deriva no se puede corregir sin el orden de inyección |
| `16_integracion_ST001198_ST001199.ipynb` | Junta lípidos (ST001199) y metabolitos polares (ST001198) de las mismas 72 muestras: orden de las clases a lo largo del día (las de anotación fiable, separadas de las de solo masa), variación compartida entre réplicas y parejas lípido-metabolito | 72 muestras emparejadas; con anotación fiable, DAG, SQDG y MGDG tienen el máximo en las primeras horas de luz; DGDG y pigmentos quedan aparte, anotados solo por masa; 68 parejas lípido-metabolito de 28 083 (FDR 5 %) |
| `17_parejas_ST001198_ST001199.ipynb` | Comprueba las parejas del cuaderno 16 barajando las réplicas, cuenta cuántas señales distintas hay detrás y describe los lípidos implicados | Ninguna de 500 barajadas alcanza las 68 parejas (máximo 14); la mayoría son una sola asociación entre 15 lípidos pesados sin identificar y seis azúcares fosfato |
| `18_respuesta_luz_ST001198.ipynb` | ST001198: cuándo cambian los metabolitos entre tiempos consecutivos y cuánto saltan al amanecer y al anochecer, frente a lo que predice su onda de 24 h | El 32 % de los metabolitos cambia entre 0 y 0,5 h; 38 saltan al amanecer y 13 al anochecer, sobre todo aminoácidos |

## Cómo reproducirlo

1. Instalar R, Jupyter y el kernel de R:

   ```r
   install.packages(c("IRkernel", "ncdf4", "BiocManager"))
   IRkernel::installspec()
   BiocManager::install(c("xcms", "Spectra", "MsExperiment"))
   ```

2. Bajar de Metabolomics Workbench los archivos brutos de ST001199 y descomprimirlos en `datos/ST001199/`. Las fichas de los estudios las bajan los propios cuadernos.
3. Abrir `jupyter lab` desde la carpeta del repositorio y ejecutar los cuadernos de `notebooks/` por orden.

Los cuadernos 01 a 12 necesitan los archivos brutos; los pasos largos son la detección de picos (cuaderno 06, alrededor de una hora) y el alineamiento (07). Los cuadernos 13 a 15 y 18 solo necesitan las fichas.

## Versiones

Los cuadernos se ejecutaron con R 4.6.0 en Windows 11 (x64) y Bioconductor 3.23.

| Paquete | Versión |
|---|---|
| xcms | 4.10.0 |
| Spectra | 1.22.0 |
| MsExperiment | 1.14.0 |
| ncdf4 | 1.24 |
| IRkernel | 1.3.2 |
