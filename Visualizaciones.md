Galería de las figuras principales del proyecto, generadas en R con ggplot2 y DHARMa o capturadas de G*Power. Pulsa una imagen para verla a tamaño completo. En la [web del proyecto](https://dvalher00.github.io/PracticasLabBio/) hay versiones interactivas: comparador de letras, calculadora de tamaño muestral y explorador del PCA.

**Contenido**: [Actividad 1](#actividad-1-germinación-de-esporas) · [Actividad 2](#actividad-2-capturas-de-insectos) · [Actividad 3](#actividad-3-eficacia-de-insecticidas)

## Actividad 1: germinación de esporas

### Análisis de poder

![Tamaño de muestra total frente a poder en G*Power](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a1_gpower.png)

*Tamaño de muestra total necesario según el poder deseado, para tres tamaños de efecto, en un ANOVA de un factor con 9 grupos. Cuanto menor es el efecto, más réplicas hacen falta.*

| Distribuciones central y no central de *F* | Convenciones de Cohen para el tamaño de efecto *f* |
|---|---|
| ![F crítica en G*Power](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/Actividad%201/grafcriticalF.png) | ![Convenciones de Cohen](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/Actividad%201/conventioneffectsize%20cohen.png) |
| *α es el área roja a la derecha de la F crítica y β el área azul a su izquierda bajo la distribución alternativa.* | *0,10 es un efecto pequeño, 0,25 medio y 0,40 grande.* |

### Germinación por tratamiento

| 8 horas | 24 horas |
|---|---|
| ![Boxplot a 8 h](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a1_boxplot_8h.png) | ![Boxplot a 24 h](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a1_boxplot_24h.png) |
| ![Violín a 8 h](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a1_violin_8h.png) | ![Violín a 24 h](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a1_violin_24h.png) |

*Porcentaje de germinación por tratamiento con las letras del test de Dunn. La germinación baja al aumentar la dosis, sobre todo a partir de 10 µg/ml. El control y el DMSO quedan en el mismo grupo en ambos tiempos.*

## Actividad 2: capturas de insectos

### Diagnóstico de los modelos con DHARMa

| Gaussiano | Poisson | Binomial negativo |
|---|---|---|
| ![DHARMa gaussiano](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a2_dharma_gaussian.png) | ![DHARMa Poisson](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a2_dharma_poisson.png) | ![DHARMa binomial negativo](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a2_dharma_negbin.png) |
| *Desviaciones de cuantiles en el gráfico de la derecha.* | *Fallan las tres pruebas: sobredispersión.* | *Puntos sobre la diagonal y sin problemas detectados.* |

En cada panel, a la izquierda está el QQ plot de los residuos simulados, que deben seguir la diagonal. A la derecha está el residuo frente a la predicción, cuyas líneas deben quedar planas en 0,25, 0,5 y 0,75.

### Capturas por tratamiento

![Boxplot de capturas por tratamiento](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a2_boxplot.png)

*Conteos por tratamiento con las letras del modelo binomial negativo. A+B queda sola en el grupo «a», con los conteos más bajos.*

## Actividad 3: eficacia de insecticidas

### P1: eficacia por año

| 2017 | 2018 |
|---|---|
| ![Eficacia 2017](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_efficacy_2017.png) | ![Eficacia 2018](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_efficacy_2018.png) |
| *CONFIDOR foliar (d) es el más eficaz, seguido de KARATE (c). CONFIDOR inyectado no se distingue del control.* | *CONFIDOR foliar y los dos EPIK forman el grupo eficaz (b). Los sulfoxaflor no se distinguen del control.* |

### Efecto de la parcela

| BLUP por parcela, 2017 | BLUP por parcela, 2018 |
|---|---|
| ![BLUP 2017](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_blups_2017.png) | ![BLUP 2018](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/Actividad%203%20%28INSECTICIDAS%20EN%20%C3%81RBOLES%29/blups_parcela2.png) |

*Desviación de cada parcela respecto a la media, con intervalo de confianza del 95 %. Si el intervalo cruza el cero, la parcela no difiere del promedio. La mayoría lo cruza.*

### P2: aplicación foliar frente a inyección

| 2017 | 2018 |
|---|---|
| ![Foliar frente a inyección 2017](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_method_2017.png) | ![Foliar frente a inyección 2018](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_method_2018.png) |
| *Para CONFIDOR la vía foliar es claramente mejor. Para sulfoxaflor no hay diferencia.* | *Ni EPIK ni sulfoxaflor cambian con el modo de aplicación.* |

### P3: curvas de mortalidad

![Curvas de mortalidad con ambos años agrupados](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_curves_pooled.png)

*Mortalidad media por periodo con los dos años agrupados. Las líneas verticales marcan los puntos de codo.*

| 2017 | 2018 |
|---|---|
| ![Curvas 2017](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_curves_2017.png) | ![Curvas 2018](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_curves_2018.png) |
| *La leyenda original etiqueta como inyección GF-2626 a 200 ml/ha y KARATE ZEON, que en realidad son foliares.* | *EPIK foliar alcanza el máximo pero cae con fuerza al final.* |

### P3: agrupamiento de tratamientos

![PCA y clústeres de la presentación](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/slides/slide-20.png)

*PCA final de la presentación. Dim1 (82,5 %) resume la eficacia, que crece hacia la izquierda. Dim2 (17,3 %) resume la persistencia, que crece hacia abajo. En rojo, el clúster de alta eficacia; en azul, el de menor eficacia.*

| Clústeres de 2018 | Escalado multidimensional (Wasserstein) |
|---|---|
| ![Clústeres 2018](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/Actividad%203%20%28INSECTICIDAS%20EN%20%C3%81RBOLES%29/clusters2018.png) | ![MDS Wasserstein](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/Actividad%203%20%28INSECTICIDAS%20EN%20%C3%81RBOLES%29/mds_pooled_wass.png) |
| *En 2018, mortalidad en el codo frente a persistencia. Los tratamientos 1, 3 y 5 (CONFIDOR foliar y EPIK) son eficaces pero caen tras el codo.* | *Las curvas de los tratamientos proyectadas en dos dimensiones según su distancia de Wasserstein.* |

![Agrupamiento jerárquico](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_hierarchical.png)

*Dendrograma de Ward con la distancia de Wasserstein entre curvas. Separa los mismos dos bloques que el k-medias.*

### Resumen de conclusiones

![Diagrama resumen](https://raw.githubusercontent.com/dvalher00/PracticasLabBio/main/docs/assets/img/a3_summary_diagram.png)

*Diagrama entregado con el informe: los dos clústeres, los tratamientos mejores y peores y las conclusiones transversales.*

### Presentación completa

Las 24 diapositivas están en la carpeta [Diapos presentación - Actividad 3](https://github.com/dvalher00/PracticasLabBio/tree/main/Diapos%20presentaci%C3%B3n%20-%20Actividad%203), en el [PDF de la presentación](https://github.com/dvalher00/PracticasLabBio/blob/main/PRESENTATION%20EFFICACY%20TREATMENT%20-%20DAVID%20VALC%C3%81RCEL.pdf) y en el carrusel de la [web](https://dvalher00.github.io/PracticasLabBio/#presentacion).
