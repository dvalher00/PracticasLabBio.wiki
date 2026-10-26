Pasos seguidos en cada actividad, de los datos a las conclusiones. Los métodos se explican en [[Análisis estadístico]] y las cifras están en [[Resultados principales]].

## Esquema común

Las tres actividades siguen el mismo ciclo: ajustar un modelo, comprobar sus supuestos y, si fallan, transformar o cambiar de modelo antes de comparar tratamientos.

```mermaid
flowchart LR
    A[Datos] --> B[Exploración y limpieza]
    B --> C[Modelo inicial]
    C --> D{¿Cumple los supuestos?}
    D -- No --> E[Transformar o cambiar de modelo]
    E --> D
    D -- Sí --> F[Comparaciones post-hoc]
    F --> G[Letras de significación y gráficos]
    G --> H[Conclusiones]
```

## Actividad 1: germinación de esporas

```mermaid
flowchart TD
    A["estudiofarmaco.txt"] --> B["Limpieza y factor tratamiento × tiempo"]
    B --> P["Análisis de poder: 9 réplicas por grupo"]
    B --> C["ANOVA de un factor"]
    C --> D{"Shapiro–Wilk y Levene"}
    D -- "Fallan los dos" --> E["Raíz cuadrada"]
    E -- "Falla Levene" --> F["Box–Cox con λ = 1,58"]
    F -- "Fallan los dos" --> G["Kruskal–Wallis a 8 h y a 24 h"]
    G --> H["Dunn con Bonferroni"]
    H --> I["Letras de significación y boxplots"]
    I --> J["Dosis recomendada: 20 µg/ml"]
```

1. **Preparar los datos**: lectura, eliminación de filas incompletas y creación del factor combinado tratamiento × tiempo.
2. **Calcular el tamaño de muestra** necesario con `pwr` y G*Power.
3. **Ajustar un ANOVA** de un factor y comprobar normalidad y homogeneidad de varianzas.
4. **Probar transformaciones**: raíz cuadrada y Box–Cox. Ninguna consigue cumplir los dos supuestos.
5. **Pasar a un test no paramétrico**: Kruskal–Wallis por separado para cada tiempo, seguido del test de Dunn.
6. **Resumir con letras** y representarlas sobre boxplots y gráficos de violín.
7. **Concluir** la dosis óptima y comprobar que el disolvente (DMSO) no explica el efecto.

## Actividad 2: capturas de insectos

```mermaid
flowchart TD
    A["capturas_insectos_.xlsx"] --> B["ANOVA clásico"]
    B --> C{"Shapiro–Wilk y Levene"}
    C -- "Falla la normalidad" --> D["Box–Cox"]
    D --> E["GLM gaussiano, Poisson y binomial negativo"]
    E --> F{"DHARMa y AIC"}
    F -- "Gaussiano: desviaciones" --> X1["Descartado"]
    F -- "Poisson: sobredispersión" --> X2["Descartado"]
    F -- "Binomial negativo: sin problemas" --> G["Modelo elegido"]
    G --> H["Contrastes de Tukey y emmeans"]
    H --> I["Letras y boxplot"]
    I --> J["A+B es el tratamiento más eficaz"]
```

1. **Leer y explorar** los conteos desde Excel.
2. **Ajustar un ANOVA clásico** y comprobar sus supuestos. Box–Cox los arregla, pero un conteo se modela mejor directamente con un GLM.
3. **Ajustar GLM** con distribución gaussiana, de Poisson y binomial negativa.
4. **Diagnosticar** cada modelo con DHARMa y compararlos por AIC.
5. **Elegir la binomial negativa**, que admite la sobredispersión de los conteos.
6. **Comparar tratamientos** con contrastes de Tukey, obtener letras y dibujarlas sobre un boxplot.

## Actividad 3: eficacia de insecticidas

```mermaid
flowchart TD
    A["Datos 2017 y 2018"] --> B["Preparación por año"]
    B --> P1["P1 · ¿Qué tratamiento es más eficaz?"]
    B --> P2["P2 · ¿Foliar o inyección?"]
    B --> P3["P3 · ¿Cuál es más persistente?"]
    P1 --> M["Modelos candidatos: lmer, Box–Cox, beta, bayesiano"]
    M --> N["LMM ponderado con nlme"]
    P2 --> N
    N --> E["emmeans con FDR, letras, R² y BLUP por parcela"]
    P3 --> C["Curvas de mortalidad y punto de codo"]
    C --> V["AUC, m codo, m final y Δ codo"]
    V --> L["Cuatro LMM y letras"]
    V --> U["Unión de 2017 y 2018"]
    U --> K["k-medias y PCA: dos clústeres"]
    E --> Z["Conclusiones y presentación para la Universidad de Bari"]
    L --> Z
    K --> Z
```

1. **Preparar cada campaña**: lectura del Excel, paso a formato largo en 2018, factores y paleta de colores fija por tratamiento.
2. **Pregunta 1, por año**: probar varios modelos mixtos, elegir el LMM ponderado, comparar tratamientos con `emmeans`, calcular la varianza explicada por tratamiento y parcela y revisar los BLUP de cada parcela.
3. **Pregunta 2, por año**: agrupar los tratamientos por producto y modo de aplicación y repetir el proceso. En 2017 se probó además un ANOVA de Welch.
4. **Pregunta 3**:
   1. Dibujar las curvas de mortalidad media por periodo y localizar el codo de cada una.
   2. Calcular AUC, mortalidad en el codo, mortalidad final y Δ codo por réplica.
   3. Compararlas entre tratamientos con cuatro LMM.
   4. Unir ambos años con códigos de tratamiento comunes y agrupar con k-medias y PCA.
5. **Revisar etiquetas**: comparar tratamientos equivalentes entre años para detectar errores de etiquetado.
6. **Comunicar**: conclusiones, diagrama resumen y presentación en inglés.

## Organización del trabajo

| Fase | Contenido | Duración aproximada |
|---|---|---|
| Arranque | Reunión con tutor y supervisor y reparto del trabajo | Primer día |
| Actividades 1 y 2 | Repaso de ANOVA, transformaciones, tests no paramétricos y GLM | Ocho o nueve días |
| Actividad 3 | Modelos mixtos, persistencia y clústeres, con entregas cada cinco a siete días | Resto de julio |
| Cierre | Informe en Quarto, presentación en inglés y memoria de prácticas | Final de las prácticas |

Para ejecutar estos pasos en tu ordenador, consulta [[Requisitos]].
