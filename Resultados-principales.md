Cifras, contrastes y conclusiones de cada actividad. Las figuras correspondientes están en [[Visualizaciones]] y los métodos en [[Análisis estadístico]].

**Contenido**: [Actividad 1](#actividad-1-germinación-de-esporas) · [Actividad 2](#actividad-2-capturas-de-insectos) · [Actividad 3](#actividad-3-eficacia-de-insecticidas)

## Actividad 1: germinación de esporas

### Tamaño de muestra

| Cálculo | Grupos | *f* | Poder | Réplicas por grupo | Total |
|---|---|---|---|---|---|
| Memoria, con G*Power y `pwr` | 9 | 0,45 | 0,75 | 8,35, que se redondea a 9 | 81 |
| Cuaderno `ACTIVIDAD1.qmd` | 9 | 0,40 | 0,70 | 9,47, que se redondea a 10 | 90 |

El ensayo tiene 9 réplicas por grupo, suficiente para un efecto grande (*f* = 0,45) con un poder de 0,75.

### Supuestos del ANOVA

ANOVA de un factor con 18 grupos (9 tratamientos × 2 tiempos) y 162 observaciones. El efecto es enorme: *F* = 154,4, p < 0,001 y η² = 0,95. Sin embargo, los supuestos no se cumplen ni con transformaciones:

| Variable respuesta | Shapiro–Wilk | Levene | ¿Válido? |
|---|---|---|---|
| % de germinación | W = 0,980, p = 0,019 | *F* = 2,18, p = 0,007 | No |
| Raíz cuadrada | W = 0,984, p = 0,058 | *F* = 2,71, p < 0,001 | No: falla la homogeneidad |
| Box–Cox (λ = 1,58) | W = 0,983, p = 0,046 | *F* = 2,00, p = 0,015 | No |

### Tests no paramétricos

| Tiempo | Kruskal–Wallis | Grados de libertad | p-valor |
|---|---|---|---|
| 8 h | χ² = 70,16 | 8 | 4,6 × 10⁻¹² |
| 24 h | χ² = 67,02 | 8 | 1,9 × 10⁻¹¹ |

### Letras de significación (Dunn con Bonferroni)

Dos tratamientos que comparten alguna letra no difieren de forma significativa.

| Tratamiento | 8 h | 24 h |
|---|---|---|
| Control | a | b |
| 1 µg/ml | a | ab |
| 2,5 µg/ml | ab | ac |
| 5 µg/ml | abc | ab |
| 7,5 µg/ml | abc | abc |
| 10 µg/ml | bc | ac |
| 20 µg/ml | c | c |
| 30 µg/ml | c | c |
| DMSO 0,35 % | a | ab |

### Conclusiones

- **Dosis recomendada: 20 µg/ml.** A 8 h la germinación cae de forma significativa respecto al control a partir de 10 µg/ml. El mayor efecto se alcanza con 20 y 30 µg/ml, que no difieren entre sí, así que basta la dosis menor.
- **A 24 h la conclusión es la misma.** La única diferencia es que 2,5 µg/ml ya se distingue del control, aunque no de 1 y 5 µg/ml, por lo que su efecto es pequeño. A 24 h la germinación es mayor en general.
- **El efecto se debe al fármaco y no al DMSO.** El control y el DMSO al 0,35 % sin fármaco no difieren en ningún tiempo.

## Actividad 2: capturas de insectos

### Medias por tratamiento

| Tratamiento | Media de capturas | Cambio respecto al control | Grupo |
|---|---|---|---|
| Control | 66,4 | — | b |
| A | 32,9 | −50 % | ab |
| B | 63,9 | −4 % | b |
| **A+B** | **15,6** | **−76 %** | **a** |

### ANOVA y transformación

| Modelo | Resultado | Shapiro–Wilk | Levene |
|---|---|---|---|
| ANOVA sobre los conteos | *F* = 2,20, p = 0,105: no significativo | W = 0,756, p < 0,001: falla | p = 0,375: cumple |
| ANOVA tras Box–Cox | *F* = 4,43, p = 0,0095: significativo | p = 0,274: cumple | p = 0,937: cumple |

Box–Cox arregla los supuestos, pero los conteos se modelan mejor directamente con un GLM, que da estimaciones interpretables en la escala original.

### Comparación de GLM

| Distribución | AIC | Test del tratamiento | Diagnóstico DHARMa |
|---|---|---|---|
| Gaussiana | 436,3 | χ² = 6,60, p = 0,086 | KS p = 0,105, dispersión p = 0,824, atípicos p = 0,274; desviaciones en residuo frente a predicción |
| Poisson | 1657,6 | χ² = 452,1, p < 0,001 | Fallan KS, dispersión y atípicos: sobredispersión grave |
| **Binomial negativa** | **382,6** | **χ² = 13,68, p = 0,003** | **KS p = 0,951, dispersión p = 0,528, atípicos p = 1; sin problemas** |

El modelo de Poisson declara significativo todo porque ignora la sobredispersión. Su deviance residual es unas 40 veces sus grados de libertad. La binomial negativa, con θ = 1,17, tiene el menor AIC y residuos correctos.

### Contrastes de Tukey (binomial negativa)

| Comparación | Estimación (escala log) | p ajustado |
|---|---|---|
| A − Control | −0,70 | 0,337 |
| B − Control | −0,04 | 1,000 |
| **A+B − Control** | **−1,45** | **0,003** |
| B − A | 0,66 | 0,389 |
| A+B − A | −0,75 | 0,295 |
| **A+B − B** | **−1,41** | **0,005** |

### Conclusiones

- **A+B es el tratamiento más eficaz.** Reduce las capturas un 76 % respecto al control y difiere de forma significativa del control y de B.
- **Control y B no se distinguen.** Ambos tienen conteos altos y muy variables, con máximos de 141 y 292.
- **A queda en una posición intermedia.** Reduce las capturas a la mitad, pero la diferencia con el control no es significativa.

## Actividad 3: eficacia de insecticidas

### P1: eficacia por año

Letras del LMM ponderado, tal como aparecen en la presentación final.

| Tratamiento | 2017 | 2018 |
|---|---|---|
| Sin tratar | a | a |
| CONFIDOR 200 OD 750 ml/ha · foliar | **d** | **b** |
| CONFIDOR 200 OD 750 ml/ha · inyección | a | — |
| KARATE ZEON 10 CS 250 ml/ha · foliar | c | — |
| EPIK 1500 g/ha · foliar | — | **b** |
| EPIK 1500 g/ha · inyección | — | **b** |
| GF-2626 (sulfoxaflor) 200 ml/ha · foliar | b | — |
| GF-2626 (sulfoxaflor) 400 ml/ha · foliar | b | a |
| GF-2626 (sulfoxaflor) 400 ml/ha · inyección | b | a |

- **2017**: CONFIDOR foliar es el más eficaz, seguido de KARATE ZEON y, por último, los tres sulfoxaflor, que no difieren entre sí pero sí del control. CONFIDOR inyectado no tiene efecto.
- **2018**: hay dos grupos. CONFIDOR foliar y EPIK en ambas aplicaciones difieren del control. Los sulfoxaflor no se distinguen del control.

### Varianza explicada por tratamiento y parcela

| Modelo | R² marginal (tratamiento) | R² condicional (+ parcela) | Parte de la parcela |
|---|---|---|---|
| P1 · 2017 | 0,279 | 0,291 | 1,1 % |
| P1 · 2018 | 0,544 | 0,697 | 15,4 % |
| P2 · 2018 | 0,535 | 0,673 | 13,8 % |

La parcela influye poco: casi nada en 2017 y algo en 2018. En ambos casos es muy inferior al efecto del tratamiento. En 2017 queda un 71 % de la variabilidad sin explicar, atribuible a variables no medidas o a condiciones ambientales.

### P2: aplicación foliar frente a inyección

| Producto | 2017 | 2018 |
|---|---|---|
| CONFIDOR 200 OD | Foliar (c) mucho mejor que inyección (a) | — |
| Sulfoxaflor | Sin diferencia: todos b | Sin diferencia: ambos a |
| EPIK | — | Sin diferencia: ambos b |

Salvo para CONFIDOR, el modo de aplicación no tiene un efecto estadísticamente significativo. Aun así, la aplicación foliar tiende a ser algo más eficaz y menos variable.

### P3: persistencia (ambos años)

Medias ± desviación típica y agrupación estadística por variable, con corrección FDR (tabla de la diapositiva 12):

| Tratamiento | AUC | m<sub>final</sub> | m<sub>codo</sub> | Δ<sub>codo</sub> | Clúster |
|---|---|---|---|---|---|
| Sin tratar | 72,8 ± 37,8 <sup>a</sup> | 20,5 ± 9,3 <sup>a</sup> | 17,0 ± 12,0 <sup>a</sup> | 3,5 ± 7,4 <sup>a</sup> | — |
| CONFIDOR 750 · inyección | 120,8 ± 59,0 <sup>ab</sup> | 24,7 ± 11,9 <sup>a</sup> | 34,1 ± 19,0 <sup>ab</sup> | −9,3 ± 17,0 <sup>ab</sup> | 2 |
| Sulfoxaflor 400 · inyección | 158,8 ± 125,5 <sup>b</sup> | 40,2 ± 26,8 <sup>b</sup> | 34,0 ± 29,5 <sup>b</sup> | 6,2 ± 23,2 <sup>abc</sup> | 2 |
| Sulfoxaflor 400 · foliar | 165,1 ± 76,6 <sup>b</sup> | 39,9 ± 19,4 <sup>b</sup> | 39,3 ± 23,1 <sup>b</sup> | 0,5 ± 23,2 <sup>abc</sup> | 2 |
| Sulfoxaflor 200 · foliar | 182,6 ± 70,1 <sup>b</sup> | 52,1 ± 23,6 <sup>bc</sup> | 45,3 ± 21,6 <sup>bc</sup> | 6,8 ± 30,9 <sup>bc</sup> | 2 |
| KARATE 250 · foliar | 280,0 ± 78,5 <sup>c</sup> | 66,8 ± 21,6 <sup>cd</sup> | 64,2 ± 17,7 <sup>cd</sup> | 2,6 ± 23,5 <sup>abc</sup> | 1 |
| EPIK 1500 · inyección | 330,8 ± 93,2 <sup>c</sup> | 64,3 ± 21,5 <sup>cd</sup> | 79,3 ± 18,2 <sup>de</sup> | −15,0 ± 16,6 <sup>c</sup> | 1 |
| CONFIDOR 750 · foliar | 379,2 ± 108,2 <sup>c</sup> | 74,5 ± 17,3 <sup>d</sup> | 83,0 ± 25,0 <sup>de</sup> | −8,5 ± 16,8 <sup>c</sup> | 1 |
| EPIK 1500 · foliar | 391,7 ± 44,2 <sup>c</sup> | 67,6 ± 13,7 <sup>d</sup> | 87,7 ± 10,8 <sup>e</sup> | −20,2 ± 17,8 <sup>bc</sup> | 1 |

Un Δ<sub>codo</sub> negativo indica que la mortalidad cae tras el codo, es decir, menos persistencia.

### PCA y clústeres

PCA de las cuatro variables estandarizadas para los ocho tratamientos, sin el control:

| Componente | Varianza explicada | Carga de AUC | Carga de m<sub>codo</sub> | Carga de m<sub>final</sub> | Carga de Δ<sub>codo</sub> | Interpretación |
|---|---|---|---|---|---|---|
| Dim1 | 82,5 % | −0,55 | −0,55 | −0,49 | 0,39 | Eficacia: más negativo, más eficaz |
| Dim2 | 17,3 % | −0,10 | −0,03 | −0,53 | −0,84 | Persistencia: más negativo, más persistente |

| Clúster | Tratamientos | Perfil |
|---|---|---|
| **1** | CONFIDOR foliar, KARATE foliar, EPIK foliar, EPIK inyección | Alta eficacia, persistencia moderada o baja |
| **2** | CONFIDOR inyección, sulfoxaflor 400 foliar, sulfoxaflor 400 inyección, sulfoxaflor 200 foliar | Menor eficacia, persistencia algo mayor pero variable |

### Conclusiones finales

- **Dos grupos de tratamientos.** La eficacia los separa con más claridad que la persistencia, que varía mucho. Hay una tendencia: los tratamientos más persistentes suelen ser menos eficaces.
- **Los mejores.** CONFIDOR 200 OD y KARATE ZEON 10 CS por vía foliar obtienen las mejores puntuaciones conjuntas. EPIK también rinde bien, pero su mortalidad decae antes.
- **El peor.** CONFIDOR 200 OD inyectado en el tronco.
- **Modo de aplicación.** Efecto pequeño y no significativo salvo para CONFIDOR. La vía foliar tiende a ser algo más eficaz y menos variable.
- **Variabilidad entre parcelas.** Muy baja en 2017 y baja en 2018. Supone menos de una quinta parte de la varianza explicada por los modelos.
- **ISOCLAST (sulfoxaflor).** Supera al control en 2017, pero no en 2018. Su eficacia es inferior a la de CONFIDOR foliar, KARATE y EPIK, aunque su mortalidad apenas decae con el tiempo.
