📚 **Proyecto de Análisis de Tratamientos: Capturas de Insectos**

Índice
[Descripción general](https://github.com/dvalher00/PracticasLabBio/wiki/_new#descripci%C3%B3n-general)

[Estructura de carpetas](https://github.com/dvalher00/PracticasLabBio/wiki/_new#estructura-de-carpetas)

[Requisitos](https://github.com/dvalher00/PracticasLabBio/wiki/_new#requisitos)

[Datos](https://github.com/dvalher00/PracticasLabBio/wiki/_new#datos)

[Análisis estadístico](https://github.com/dvalher00/PracticasLabBio/wiki/_new#an%C3%A1lisis-estad%C3%ADstico)

[Flujo de trabajo](https://github.com/dvalher00/PracticasLabBio/wiki/_new#flujo-de-trabajo)

[Resultados principales](https://github.com/dvalher00/PracticasLabBio/wiki/_new#resultados-principales)

[Visualizaciones](https://github.com/dvalher00/PracticasLabBio/wiki/_new#visualizaciones)

[Referencias](https://github.com/dvalher00/PracticasLabBio/wiki/_new#referencias)

Descripción general
Este proyecto evalúa la eficacia y persistencia de diferentes tratamientos aplicados a insectos, analizando los resultados experimentales mediante modelos estadísticos avanzados (ANOVA, GLM, modelos binomial negativo, beta y gamma).
Se utilizan diferentes modos de aplicación (foliar, inyección) y se explora la variabilidad entre parcelas y tratamientos.

Estructura de carpetas
bash
Copiar
Editar
.
├── data/               # Archivos de datos (Excel, CSV)
├── scripts/            # Scripts de análisis en R
├── figures/            # Gráficas y visualizaciones
├── results/            # Resultados estadísticos y tablas resumen
├── docs/               # Documentación, informes y presentación
└── README.md           # Introducción rápida al proyecto
Requisitos
R >= 4.0

Paquetes: readxl, pwr, car, MASS, DHARMa, betareg, statmod, fitdistrplus, multcomp, emmeans, multcompView, ggplot2

(Opcional: Quarto para informes reproducibles)

Datos
capturas_insectos_.xlsx: Fichero principal de datos de conteo de insectos por tratamiento, parcela y réplica.

Variables principales:

Conteo: Número de insectos capturados

Tratamiento: Tipo de tratamiento aplicado

Otras variables: modo de aplicación, fecha, parcela

Análisis estadístico
Exploración de datos y cálculo de estadísticos descriptivos.

ANOVA y comprobación de supuestos (normalidad y homogeneidad).

Transformación Box-Cox si los datos no cumplen normalidad.

Modelos GLM (Poisson, binomial negativa, Gamma, beta) para ajustar la naturaleza de los datos.

Comparaciones post-hoc (Tukey, emmeans) para diferencias entre tratamientos.

Diagnóstico de residuos y verificación del ajuste (DHARMa).

Visualización mediante boxplots y gráficos de residuos.

Flujo de trabajo
Instala dependencias y abre el script principal en scripts/.

Ejecuta el análisis exploratorio y verifica supuestos.

Prueba los diferentes modelos y selecciona el que mejor ajuste los datos.

Realiza comparaciones post-hoc y visualiza los resultados.

Consulta las figuras y tablas en figures/ y results/.

Resultados principales
Se identifican dos grupos principales de tratamientos según eficacia y persistencia.

Los tratamientos foliares muestran, de media, mayor eficacia.

La persistencia no está explicada por el modo de aplicación, sino que varía según tratamiento.

La variabilidad entre parcelas es baja; los tratamientos explican la mayor parte de la variabilidad observada.

El modelo binomial negativo suele ajustar mejor los datos de conteo.

Visualizaciones
Boxplots comparativos por tratamiento

Diagnóstico de residuos de modelos

Diagramas de clusters de tratamientos (ej: Mermaid)

Tablas de agrupamiento estadístico con medias y desviaciones estándar

Referencias
Manual de R (CRAN)

Documentación de Quarto

Análisis de datos con GLM - Universidad de Alicante

Scripts y materiales propios del proyecto