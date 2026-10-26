Métodos estadísticos de cada actividad y conceptos clave. El orden en que se aplicaron está en [[Flujo de trabajo]] y las cifras en [[Resultados principales]].

**Contenido**: [Comprobación de supuestos](#comprobación-de-supuestos) · [Actividad 1](#actividad-1-germinación-de-esporas) · [Actividad 2](#actividad-2-capturas-de-insectos) · [Actividad 3](#actividad-3-eficacia-de-insecticidas) · [Conceptos clave](#conceptos-clave)

## Comprobación de supuestos

Todas las actividades siguen la misma lógica: ajustar un modelo, comprobar si cumple sus supuestos y, si no, transformar los datos o cambiar de modelo antes de comparar tratamientos.

| Herramienta | Qué comprueba | Dónde se usa |
|---|---|---|
| Shapiro–Wilk | Normalidad de los residuos | ANOVA de las actividades 1 y 2 |
| Levene | Homogeneidad de varianzas entre grupos | ANOVA de las actividades 1 y 2 |
| DHARMa | Uniformidad (KS), dispersión, valores atípicos y patrón residuo frente a predicción, con residuos cuantílicos simulados | GLM de la Actividad 2 y modelos mixtos de la Actividad 3 |
| Anderson–Darling con *bootstrap* paramétrico | Normalidad de los residuos normalizados de un modelo con varianzas por grupo | Modelos `nlme` de la Actividad 3 |
| `descdist` (fitdistrplus) | Qué distribución teórica se parece más a los datos | Primera exploración de la Actividad 3 |

Cuando fallan los supuestos se prueban, por este orden, la raíz cuadrada y la transformación **Box–Cox** con el λ óptimo. Si siguen fallando, se cambia de modelo: un test no paramétrico, un GLM con otra distribución o un modelo mixto con varianzas por grupo.

## Actividad 1: germinación de esporas

- **Análisis de poder a priori.** Tamaño de muestra para un ANOVA de un factor con 9 grupos, calculado con `pwr.anova.test` y comprobado con G*Power.
- **ANOVA de un factor** sobre el factor combinado tratamiento × tiempo (18 niveles), con tamaño de efecto η² (`DescTools::EtaSq`).
- **Transformaciones** de raíz cuadrada y Box–Cox (`MASS::boxcox`) para intentar cumplir los supuestos.
- **Kruskal–Wallis**, alternativa no paramétrica al ANOVA, por separado para 8 h y 24 h.
- **Test de Dunn** con corrección de Bonferroni (`FSA::dunnTest`) como comparación post-hoc. Es el equivalente no paramétrico de Tukey.
- **Letras de significación** con `multcompView` para resumir qué tratamientos difieren.

## Actividad 2: capturas de insectos

- **ANOVA clásico** con Shapiro–Wilk, Levene y Box–Cox.
- **Modelos lineales generalizados** con distintas distribuciones, comparados con DHARMa y AIC:

  | Distribución | Enlace | Adecuada para conteos |
  |---|---|---|
  | Gaussiana | Identidad | No: admite valores negativos y varianza constante |
  | Poisson | Logaritmo | Solo si la varianza es igual a la media |
  | Binomial negativa (`MASS::glm.nb`) | Logaritmo | Sí: permite sobredispersión |

  Beta y gamma se mencionan en las conclusiones como comparación, pero el cuaderno no guarda su diagnóstico.

- **Contrastes de Tukey** sobre el modelo binomial negativo con `multcomp::glht`.
- **Medias marginales** con `emmeans` y letras de significación con `cld`.

## Actividad 3: eficacia de insecticidas

### Modelo final: LMM ponderado

La mortalidad de cada réplica se modela con el tratamiento como efecto fijo y la parcela como efecto aleatorio. Cada tratamiento tiene su propia varianza residual para absorber la heterocedasticidad (`nlme::lme` con `varIdent`):

$$
y_{ij} = \mu + \beta_i + b_j + \varepsilon_{ij}, \qquad b_j \sim N(0, \tau^2), \qquad \varepsilon_{ij} \sim N(0, \sigma_i^2)
$$

donde $\beta_i$ es el efecto del tratamiento $i$, $b_j$ el efecto aleatorio de la parcela $j$ y $\sigma_i^2$ la varianza residual propia de cada tratamiento.

### Modelos candidatos

Para cada pregunta y año se probaron varios modelos antes de quedarse con el ponderado:

| Modelo | Paquete | 2017 | 2018 |
|---|---|---|---|
| LMM lineal | `lme4::lmer` | Normalidad sí, homogeneidad no | Normalidad sí, homogeneidad no |
| LMM con Box–Cox o logaritmo | `lme4::lmer` | Falla homogeneidad y KS | Falla normalidad y homogeneidad |
| GLMM beta, con la mortalidad reescalada a (0, 1) | `glmmTMB` | Falla distribución y homogeneidad | Falla normalidad y homogeneidad |
| Modelo bayesiano | `brms` | Explorado | — |
| **LMM ponderado** | `nlme::lme` + `varIdent` | **Elegido**: normalidad aceptada y mejor ajuste | **Elegido**: normalidad aceptada y mejor ajuste |

Para la pregunta sobre el modo de aplicación de 2017 se probó además un **ANOVA de Welch** con post-hoc de **Games–Howell**, que no exige varianzas iguales pero ignora el efecto de la parcela. Por eso el modelo final volvió a ser el LMM ponderado.

**Por qué residuos normalizados.** En un modelo con varianzas distintas por tratamiento, los residuos crudos tienen escalas diferentes. Los residuos normalizados se dividen por la desviación típica estimada de cada grupo y permiten evaluar la normalidad de forma justa. Como los parámetros se estiman con los mismos datos, la distribución de Anderson–Darling bajo la hipótesis nula se obtiene por *bootstrap* paramétrico en lugar de usar el test clásico.

### Comparaciones y varianza explicada

- **Análisis de la deviance** con test de Wald (tipo II) y razón de verosimilitudes.
- **Medias marginales** con `emmeans` y corrección FDR, resumidas en letras con `cld`.
- **R² marginal y condicional** de Nakagawa y Schielzeth: proporción de varianza explicada por los efectos fijos y por fijos más aleatorios.

$$
R^2_m = \frac{\sigma^2_f}{\sigma^2_f + \sigma^2_b + \sigma^2}, \qquad R^2_c = \frac{\sigma^2_f + \sigma^2_b}{\sigma^2_f + \sigma^2_b + \sigma^2}
$$

- **BLUP**: predicción del efecto aleatorio de cada parcela, con su intervalo de confianza. Una parcela cuyo intervalo cruza el cero no difiere del promedio.

### Persistencia: punto de codo y variables resumen

Para cada curva de mortalidad media por periodo se localiza el **codo**: el punto más alejado del segmento que une el primer y el último punto de la curva.

$$
i^{*} = \underset{i \in \{2, \dots, n-1\}}{\arg\max}\; d(i), \qquad
d(i) = \frac{\left| (x_n - x_1)(y_i - y_1) - (y_n - y_1)(x_i - x_1) \right|}{\sqrt{(x_n - x_1)^2 + (y_n - y_1)^2}}
$$

Con él se calculan cuatro variables por réplica, que se comparan entre tratamientos con cuatro LMM y corrección FDR:

| Variable | Definición | Qué mide |
|---|---|---|
| AUC | Área bajo la curva de mortalidad | Eficacia acumulada |
| m<sub>codo</sub> | Mortalidad en el periodo del codo | Eficacia máxima |
| m<sub>final</sub> | Mortalidad en el último periodo | Eficacia al final del ensayo |
| Δ<sub>codo</sub> | m<sub>final</sub> − m<sub>codo</sub> | Persistencia: si es negativo, la mortalidad cae tras el codo |

> El informe y la presentación escriben la definición como m<sub>codo</sub> − m<sub>final</sub>, pero los valores calculados y las conclusiones corresponden a m<sub>final</sub> − m<sub>codo</sub>.

### Agrupamiento de tratamientos

- **k-medias** sobre las cuatro variables estandarizadas. El número de grupos se eligió con los métodos de la silueta y del estadístico *gap*: tres clústeres en 2017 por separado y dos en el análisis conjunto de ambos años, que es el de la presentación.
- **PCA** con `prcomp(scale = TRUE)` para representar los clústeres en dos dimensiones (`factoextra::fviz_cluster`).
- **Enfoque alternativo**: distancia de Wasserstein entre curvas (`transport`), con agrupamiento jerárquico de Ward y escalado multidimensional (MDS).

## Conceptos clave

| Concepto | Explicación |
|---|---|
| **Ciencia de datos frente a análisis de datos** | El analista de datos responde a las preguntas concretas que se le plantean, con análisis descriptivo, visualización y modelos estadísticos. El científico de datos va más allá: modelización predictiva, aprendizaje automático y creación de software reutilizable, y formula preguntas nuevas. |
| **Poder estadístico** | Probabilidad de detectar un efecto real cuando existe (1 − β). Depende del tamaño del efecto, del tamaño de muestra y de α. Lo habitual es exigir 0,80; en la Actividad 1 se aceptó 0,75 por tratarse de un ensayo sencillo. |
| **Tamaño del efecto *f* de Cohen** | Medida del efecto en un ANOVA. Por convención, 0,10 es pequeño, 0,25 medio y 0,40 grande. |
| **η² (eta cuadrado)** | Proporción de la variabilidad total que explica el factor del ANOVA. |
| **Transformación Box–Cox** | Familia de transformaciones de potencia con un parámetro λ que se elige para acercar los datos a la normalidad y homogeneizar varianzas. |
| **Letras de significación** | Resumen de un post-hoc: dos tratamientos que comparten una letra no difieren de forma significativa. |
| **Corrección por comparaciones múltiples** | Ajuste de los p-valores cuando se hacen muchas comparaciones: Bonferroni, Holm, Tukey, Šidák o FDR (Benjamini–Hochberg). |
| **Sobredispersión** | Varianza mayor que la media en datos de conteo. Invalida el modelo de Poisson y se resuelve con la binomial negativa. |
| **Factor anidado y factor cruzado** | Un factor es anidado si sus niveles solo existen dentro de los de otro: la clase 2 del colegio B no es la clase 2 del colegio C. Es cruzado si los mismos niveles aparecen en todos los del otro, como el tiempo (8 y 24 h) dentro de cada tratamiento en la Actividad 1. |
| **Efecto fijo y efecto aleatorio** | Un efecto fijo es un factor controlado cuyo efecto se quiere estimar, como el tratamiento. Un efecto aleatorio recoge variabilidad no controlada que se supone normal, como la parcela. |
| **LMM y GLMM** | Modelos lineales (o generalizados) mixtos: combinan efectos fijos y aleatorios. |
| **LMM ponderado** | Modelo mixto que estima una varianza residual por grupo para tratar la heterocedasticidad. |
| **BLUP** | Mejor predictor lineal insesgado de un efecto aleatorio: cuánto se desvía cada parcela de la media una vez descontados los efectos fijos. |
| **Punto de codo** | Punto de una curva donde el ritmo de cambio se frena de forma más marcada. |
