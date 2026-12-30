# mzLab

Cuadernos de pruebas de metabolómica por LC-MS, en Jupyter con kernel de R. Lo que funcione aquí pasará después, limpio, a mzSuite.

![Resumen del flujo y de los resultados de ST001199](figuras/flujo_ST001199.png)

## Datos

Curso diurno de *Synechocystis* sp. PCC 6803 (Werner et al. 2019, doi:10.1111/tpj.14320), en Metabolomics Workbench, estudios ST001195 a ST001199. Se empieza por ST001199: LC-MS no dirigida de la fase no polar en un Q-TOF.

Los datos se guardan en `datos/`, que no se sube al repositorio.

## Cuadernos

| Cuaderno | Qué hace | Estado |
|---|---|---|
| `01_diseno_ST001199.ipynb` | Baja la ficha del estudio, construye la hoja de muestras y comprueba el diseño | Ejecutado: 83 inyecciones (70 muestras, 13 QC), 24 tiempos |
| `02_brutos_ST001199.ipynb` | Inventario de los CDF, búsqueda de la correspondencia archivo-muestra y primer vistazo a las tres funciones de una inyección | Ejecutado: 85 inyecciones, tres funciones, centroide; la muestra va en `experiment_title` |
| `03_inyecciones_ST001199.ipynb` | Hoja de inyecciones: une archivo, muestra, hora y tiempo; revisa repetidos, muestras 68-69 y aleatorización | Ejecutado: 85 inyecciones (72 muestras, 13 QC); tiempo 0 = 07:00 |
| `04_primer_vistazo_ST001199.ipynb` | Lee con `Spectra` la función 01 de 6 muestras y 3 QC; mide ancho de pico, dispersión de m/z y deriva en iones de referencia | Ejecutado: picos de 5 a 22 s en la base, dispersión de m/z de 2,6 ppm, sin deriva apreciable |
| `05_centwave_ST001199.ipynb` | Detección de picos con centWave en las mismas 9 inyecciones y comprobación frente a los iones de referencia | Ejecutado: 60 163 picos, iones de referencia 90 de 90, 6 min |
| `06_picos_85_ST001199.ipynb` | centWave en las 85 inyecciones, fusión de picos partidos, picos y señal de los QC a lo largo de la secuencia | Ejecutado: 506 702 picos en 63 min; iones de referencia en 85 de 85; los QC pierden un 15 % de señal |
| `07_features_ST001199.ipynb` | Alineamiento con los QC, correspondencia entre inyecciones y relleno de huecos: primera matriz de features | Ejecutado: 13 182 features x 85 inyecciones; huecos del 65 % al 1,7 % tras el relleno |
| `08_control_calidad_ST001199.ipynb` | Filtro de presencia en los QC, corrección de la deriva solo donde mejora (recta o LOESS, evaluadas dejando un QC fuera) y filtro de CV | Ejecutado: 13 182 → 2870 → 2435 features; se corrigen 980 (574 LOESS, 406 recta) |
| `09_limpieza_ST001199.ipynb` | Contaminantes probables (series de siliconas, masas conocidas) y agrupación de isótopos, aductos y dímeros en compuestos | Ejecutado: 2435 features → 1331 compuestos → 1153 sin contaminantes probables |
| `10_ciclo_ST001199.ipynb` | Señal por muestra, normalización, PCA, compuestos que cambian (ANOVA) y que oscilan (cosinor), hora del máximo; contaminantes como control negativo | Ejecutado: 407 de 1153 compuestos con ritmo de 24 h (35 %); 12 % en los contaminantes probables |
| `11_anotacion_ST001199.ipynb` | Anotación por masa exacta frente a lípidos de membrana, pigmentos y quinonas esperados; apoyo por varios aductos y por orden de elución; estimación de coincidencias casuales | Ejecutado: 152 compuestos con candidato, 6 apoyados por dos aductos (MGDG); 62 % de los MGDG anotados son rítmicos |
| `12_predecir_hora_ST001199.ipynb` | Predicción de la hora con regresión ridge, validada con réplica excluida y con tiempo excluido, y tres controles | Ejecutado: error mediano de 0,76 h (réplica excluida) y 0,81 h (tiempo excluido); 3,67 h con las horas barajadas |
| `13_proyecto_PR000807.ipynb` | Baja las fichas de los otros cuatro estudios del proyecto (ST001195 a ST001198) y compara técnica, muestras y tiempos | Ejecutado: cinco fichas; tres estudios por GC-MS y dos por LC-MS; ST001198 trae 137 metabolitos con nombre; los tiempos coinciden (ST001195, desplazados 3 h) |
| `14_tabla_ST001198.ipynb` | ST001198 (LC-MS/MS dirigida de la fase polar): lee la tabla de los autores y revisa tiempos, huecos, repetibilidad en los QC, metabolitos no independientes y factor común | Ejecutado: 137 metabolitos, 72 muestras y 13 QC; CV mediano del 21 % en los QC; cuatro familias de metabolitos no independientes |
| `15_ciclo_ST001198.ipynb` | ST001198: prueba si se puede corregir la deriva, separa el factor común y busca ritmos de 24 h en dos escalas (por célula y relativa), con resumen por clase de metabolito | Ejecutado: 69 metabolitos analizados; 61 (88 %) con ritmo de 24 h en la escala relativa y 65 (94 %) por célula; la deriva no se puede corregir sin el orden de inyección |
| `16_integracion_ST001198_ST001199.ipynb` | Junta lípidos (ST001199) y metabolitos polares (ST001198) de las mismas 72 muestras: orden de las clases a lo largo del día, variación compartida entre réplicas y parejas lípido-metabolito | Ejecutado: 72 muestras emparejadas; las clases se ordenan a lo largo del día; 68 parejas lípido-metabolito de 28 083 (FDR 5 %) |
| `17_parejas_ST001198_ST001199.ipynb` | Comprueba las parejas del cuaderno 16 barajando las réplicas, cuenta cuántas señales distintas hay detrás y describe los lípidos implicados | Ejecutado: ninguna de 500 barajadas alcanza las 68 parejas (máximo 14); la mayoría son una sola asociación entre 15 lípidos pesados sin identificar y seis azúcares fosfato |
| `18_respuesta_luz_ST001198.ipynb` | ST001198: cuándo cambian los metabolitos entre tiempos consecutivos y cuánto saltan al amanecer y al anochecer, frente a lo que predice su onda de 24 h | Probado con la tabla real: el 32 % cambia entre 0 y 0,5 h; 38 metabolitos saltan al amanecer y 13 al anochecer |

## Puesta en marcha

```r
install.packages("IRkernel")
IRkernel::installspec()      # registra el kernel de R en Jupyter
```

Después, `jupyter lab` desde la carpeta del repositorio y abrir `notebooks/`.
