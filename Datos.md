Conjuntos de datos de cada actividad, su estructura y la preparación previa al análisis.

| Actividad | Archivo | Tipo de ensayo | Observaciones |
|---|---|---|---|
| 1 | [`estudiofarmaco.txt`](https://github.com/dvalher00/PracticasLabBio/blob/main/Actividad%201/estudiofarmaco.txt) | Laboratorio: germinación de esporas | 162 analizadas: 9 tratamientos × 2 tiempos × 9 réplicas |
| 2 | [`capturas_insectos_.xlsx`](https://github.com/dvalher00/PracticasLabBio/blob/main/Actividad%202/capturas_insectos_.xlsx) | Campo: conteo de capturas | 40: 4 tratamientos × 10 réplicas |
| 3 | No incluido por confidencialidad | Semicampo en Italia, 2017 y 2018 | Mortalidad por réplica, parcela y periodo |

## Actividad 1: germinación de esporas

Ensayo de laboratorio para medir la potencia y la cinética de un fármaco sobre la germinación de esporas de un hongo.

**Archivo**: texto separado por tabuladores con cuatro columnas.

| Columna | Descripción |
|---|---|
| `trt` | Tratamiento: `C` (control), `1`, `2.5`, `5`, `7.5`, `10`, `20` y `30` µg/ml de fármaco con DMSO, y `DMSO_35` (DMSO al 0,35 % sin fármaco) |
| `time` | Tiempo de incubación: 8 o 24 horas |
| `replica` | Número de réplica, de 1 a 9 |
| `%_germinados` | Porcentaje de esporas germinadas. R lo lee como `X._germinados`. |

**Preparación**

1. Eliminación de filas incompletas con `na.omit`.
2. Control de valores imposibles: los porcentajes mayores que 100 se dividen entre 10. En el fichero actual no hay ninguno.
3. Factor `trt` con los niveles ordenados de menor a mayor dosis.
4. Factor combinado `trtf` = tratamiento × tiempo, con 18 niveles, para el ANOVA conjunto.
5. Subconjuntos separados de 8 h y 24 h para los tests no paramétricos.

> **Nota sobre el fichero.** El archivo tiene 163 filas de datos porque la réplica 3 de 2,5 µg/ml a 8 h aparece duplicada. El ANOVA del informe trabaja con 162 observaciones, es decir, 9 réplicas por grupo.

## Actividad 2: capturas de insectos

Conteo de insectos capturados bajo cuatro condiciones.

| Columna | Descripción |
|---|---|
| `Tratamiento` | `Control`, `A`, `B` y `A+B` (combinación de ambos) |
| `Replica` | Número de réplica, de 1 a 10 |
| `Conteo` | Número de insectos capturados |

**Resumen**: los conteos van de 0 a 292, con mediana 26,5 y media 44,7. La distribución está muy sesgada a la derecha y tiene valores atípicos altos en A y B.

**Preparación**: `Tratamiento` se convierte en factor con `Control` como nivel de referencia. Para la transformación Box–Cox se suma 0,00001 a los conteos, porque hay ceros.

## Actividad 3: eficacia de insecticidas en semicampo

Datos de dos campañas de ensayos de semicampo en Italia cedidos por la Universidad de Bari. **Son confidenciales**: no están en el repositorio y el informe omite los resúmenes y tablas que los revelan.

**Variables principales**

| Variable | Descripción |
|---|---|
| `year` | Campaña: 2017 o 2018 |
| `Trt` | Código de tratamiento (tablas más abajo) |
| `PLOT` | Parcela, codificada como bloque y número, por ejemplo 101 a 407 |
| `periodo` | Periodo de muestreo: 6 en 2017 y 8 en 2018 |
| `mortalidad` | Mortalidad acumulada de *Philaenus spumarius*, en % |

**Tratamientos de 2017**

| Trt | Producto | Material | Concentración | Dosis | Aplicación |
|---|---|---|---|---|---|
| 1 | Sulfoxaflor | GF-2626 | 120 g i.a./l (SC) | 200 ml/ha | Foliar |
| 2 | Sulfoxaflor | GF-2626 | 120 g i.a./l (SC) | 400 ml/ha | Foliar |
| 3 | Sulfoxaflor | GF-2626 | 120 g i.a./l (SC) | 400 ml/ha | Inyección en tronco |
| 4 | Imidacloprid | CONFIDOR 200 OD | 200 g i.a./l (OD) | 750 ml/ha | Foliar |
| 5 | Imidacloprid | CONFIDOR 200 OD | 200 g i.a./l (OD) | 750 ml/ha | Inyección en tronco |
| 6 | Lambda-cihalotrina | KARATE ZEON 10 CS | 100 g i.a./l (CS) | 250 ml/ha | Foliar |
| 7 | Sin tratar | — | — | — | — |

**Tratamientos de 2018**

| Trt | Producto | Material | Concentración | Dosis | Aplicación |
|---|---|---|---|---|---|
| 1 | Imidacloprid | CONFIDOR 200 OD | 200 g i.a./l (OD) | 750 ml/ha | Foliar |
| 2 | Sulfoxaflor | GF-2626 | 120 g i.a./l (SC) | 400 ml/ha | Foliar |
| 3 | EPIK | EPIK | 50 g i.a./kg (WP) | 1500 g/ha | Foliar |
| 4 | Sulfoxaflor | GF-2626 | 120 g i.a./l (SC) | 400 ml/ha | Inyección en tronco |
| 5 | EPIK | EPIK | 50 g i.a./kg (WP) | 1500 g/ha | Inyección en tronco |
| 6 | Sin tratar | — | — | — | — |

ISOCLAST es la marca comercial del sulfoxaflor; GF-2626 es el código de la formulación ensayada. Los números de tratamiento no se corresponden entre años: por ejemplo, CONFIDOR foliar es el 4 en 2017 y el 1 en 2018.

**Preparación**

1. **2018**: los datos se extraen del Excel en formato ancho, con una columna de mortalidad por periodo, y se pasan a formato largo con la variable `periodo`. La mortalidad se multiplica por 100 para expresarla en %.
2. **Factores**: `year`, `Trt`, `PLOT` y `periodo` se convierten en factores.
3. **Pregunta 2**: se crea un factor que agrupa producto y modo de aplicación. No se puede anidar el modo de aplicación porque el control y KARATE no tienen versión inyectada.
4. **Pregunta 3**: para cada curva de mortalidad se calculan el área bajo la curva, la mortalidad en el codo, la mortalidad final y su diferencia. Después se unen 2017 y 2018 en un único conjunto con códigos de tratamiento comunes, como `CONFIDOR_750_FOLIAR`.
5. **Control de calidad**: el apéndice del informe compara las medias de los tratamientos equivalentes entre años. Así se detectó un etiquetado cruzado entre campañas que obligó a corregir colores y etiquetas.
