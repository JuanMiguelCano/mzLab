# mzLab

Cuadernos de pruebas de metabolómica por LC-MS, en Jupyter con kernel de R. Lo que funcione aquí pasará después, limpio, a mzSuite.

## Datos

Curso diurno de *Synechocystis* sp. PCC 6803 (Werner et al. 2019, doi:10.1111/tpj.14320), en Metabolomics Workbench, estudios ST001195 a ST001199. Se empieza por ST001199: LC-MS no dirigida de la fase no polar en un Q-TOF.

Los datos se guardan en `datos/`, que no se sube al repositorio.

## Cuadernos

| Cuaderno | Qué hace | Estado |
|---|---|---|
| `01_diseno_ST001199.ipynb` | Baja la ficha del estudio, construye la hoja de muestras y comprueba el diseño | Escrito, sin ejecutar con la ficha real |

## Puesta en marcha

```r
install.packages("IRkernel")
IRkernel::installspec()      # registra el kernel de R en Jupyter
```

Después, `jupyter lab` desde la carpeta del repositorio y abrir `notebooks/`.
