Guía de lo que hay en el repositorio. La página principal de GitHub mezcla carpetas y documentos sueltos; esta página explica qué es cada cosa y por dónde empezar.

## Qué abrir primero

| Si quieres… | Abre |
|---|---|
| Ver el proyecto entero de forma visual e interactiva | La [web del proyecto](https://dvalher00.github.io/PracticasLabBio/) |
| Leer la memoria completa de las prácticas | [Memoria de prácticas externas (PDF)](https://github.com/dvalher00/PracticasLabBio/blob/main/Memoria%20de%20pr%C3%A1cticas%20externas%20-%20David%20Valc%C3%A1rcel%20Herrera.pdf) |
| Ver los resultados de la Actividad 3 resumidos | [Presentación (PDF)](https://github.com/dvalher00/PracticasLabBio/blob/main/PRESENTATION%20EFFICACY%20TREATMENT%20-%20DAVID%20VALC%C3%81RCEL.pdf) |
| Leer el código y los resultados de la Actividad 1 o 2 | El PDF del informe: [Actividad 1](https://github.com/dvalher00/PracticasLabBio/blob/main/Actividad%201/ACTIVIDAD1.pdf) · [Actividad 2](https://github.com/dvalher00/PracticasLabBio/blob/main/Actividad%202/ACTIVIDAD2.pdf) |
| Ejecutar o modificar los análisis | Los cuadernos `.qmd` de cada actividad (ver [[Requisitos]]) |

## Árbol del repositorio

```
PracticasLabBio/
├── README.md
├── Memoria de prácticas externas - David Valcárcel Herrera.pdf / .docx
├── PRESENTATION EFFICACY TREATMENT - DAVID VALCÁRCEL.pdf / .pptx
│
├── Actividad 1/                          Germinación de esporas
│   ├── ACTIVIDAD1.qmd                    Cuaderno Quarto (código + texto)
│   ├── ACTIVIDAD1.html / .pdf            Informe generado
│   ├── ACTIVIDAD1_files/                 Recursos del informe HTML
│   ├── actividad1.R                      El mismo análisis como script de R
│   ├── estudiofarmaco.txt                Datos
│   ├── Libreta actividad 1 - …docx       Borrador en Word (el .qmd lo contiene todo)
│   ├── images/                           Capturas usadas en el cuaderno
│   ├── boxplot8h.png, boxplot24h.png     Boxplots con letras de significación
│   ├── violinplot8h.png, violinplot24h.png
│   ├── poder estadistico 0.5-0.95.png    Capturas de G*Power
│   ├── poder estadístico 0.1-0.95.png
│   ├── grafcriticalF.png
│   ├── conventioneffectsize cohen.png
│   └── .RData, .Rhistory                 Sesión de R guardada
│
├── Actividad 2/                          Capturas de insectos
│   ├── ACTIVIDAD2.qmd                    Cuaderno Quarto
│   ├── ACTIVIDAD2.html / .pdf            Informe generado
│   ├── ACTIVIDAD2_files/                 Recursos del informe HTML
│   ├── ACTIVIDAD2_sinquarto.R            El mismo análisis como script de R
│   └── capturas_insectos_.xlsx           Datos
│
├── Actividad 3 (INSECTICIDAS EN ÁRBOLES)/   Eficacia de insecticidas
│   ├── ACTIVIDAD3.html                   Informe completo con el código
│   ├── ACTIVIDAD3_files/                 Recursos del informe HTML
│   ├── PRESENTATION EFFICACY TREATMENT - DAVID VALCÁRCEL.pdf / .pptx   Versión previa (julio)
│   └── *.png                             Figuras exportadas (tabla más abajo)
│
├── Diapos presentación - Actividad 3/    Las 24 diapositivas en PNG
│
└── docs/                                 Web del proyecto (GitHub Pages)
    ├── index.html, css/, js/
    ├── assets/img/, assets/slides/, assets/docs/
    └── PLAN.md                           Plan de diseño de la web
```

## Detalle por carpeta

### Raíz

| Archivo | Contenido |
|---|---|
| `README.md` | Presentación breve y enlace a la web. |
| `Memoria de prácticas externas … .pdf` / `.docx` | Memoria entregada: datos de las prácticas, desarrollo, resumen de las tres actividades y valoración personal. |
| `PRESENTATION EFFICACY TREATMENT … .pdf` / `.pptx` | Presentación en inglés de la Actividad 3 para la Universidad de Bari. Es la versión final, de septiembre de 2025, con 24 diapositivas. |

### Actividad 1

El análisis principal está en `ACTIVIDAD1.qmd`, y `actividad1.R` es la versión en script sin Quarto. Las imágenes sueltas son las figuras finales y las capturas de G*Power del análisis de poder. `.RData` y `.Rhistory` son archivos de sesión de RStudio y no hacen falta para reproducir nada.

### Actividad 2

Misma organización que la Actividad 1. `ACTIVIDAD2_sinquarto.R` contiene el análisis como script.

### Actividad 3 (INSECTICIDAS EN ÁRBOLES)

La presentación que hay en esta carpeta es una versión previa, de julio de 2025, con 23 diapositivas; la final está en la raíz del repositorio.

Los datos de esta actividad son confidenciales y **no están en el repositorio**. El informe HTML contiene el código y las salidas que no revelan datos. Se omiten los resúmenes y tablas de los datos crudos. Las figuras exportadas son estas:

| Archivo | Figura |
|---|---|
| `combinado14.png` | Eficacia por tratamiento en 2017, versión de la presentación |
| `combinado11.png` | Eficacia por tratamiento en 2017, versión anterior con otras letras |
| `combinado21-24.png` | Eficacia por tratamiento en 2018 |
| `combinado13_parte2.png` | Aplicación foliar frente a inyección en 2017 |
| `combinado22_parte2.png` | Aplicación foliar frente a inyección en 2018 |
| `blups_parcela1.png`, `blups_parcela2.png` | Efectos aleatorios de parcela (BLUP) con intervalos de confianza, 2017 y 2018 |
| `curveswithin2017.png`, `curveswithin2017_sep.png` | Curvas de mortalidad de 2017, juntas y por separado |
| `curveswithin2018.png`, `curveswithin2018_sep.png` | Curvas de mortalidad de 2018, juntas y por separado |
| `curves_allpooled.png` | Curvas de mortalidad con los dos años agrupados |
| `elbow_table_2017.png`, `elbow_table_2018.png` | Periodo y mortalidad en el codo de cada curva |
| `clusters2017.png`, `clusters2018.png` | Clústeres de tratamientos por año |
| `pcaclusters2017.png`, `pcaclusters2018.png` | Clústeres sobre las dos primeras componentes principales, por año |
| `pcaclusters_pool.png` | PCA conjunto en una versión anterior que incluía el control; el de la presentación está en la diapositiva 20 |
| `hiera_pooled_wass.png`, `mds_pooled_wass.png` | Agrupamiento jerárquico y escalado multidimensional con distancia de Wasserstein |
| `DIAGRAMA_GENERAL_1.png` | Diagrama resumen de las conclusiones |

### Diapos presentación - Actividad 3

Las 24 diapositivas exportadas como imagen (`Diapositiva1.PNG` a `Diapositiva24.PNG`), útiles para verlas sin descargar el PowerPoint.

### docs

Web del proyecto, publicada con GitHub Pages en [dvalher00.github.io/PracticasLabBio](https://dvalher00.github.io/PracticasLabBio/). Es HTML, CSS y JavaScript sin dependencias. Cualquier cambio en esta carpeta que llegue a la rama `main` se publica solo. `PLAN.md` documenta el diseño y las decisiones tomadas.

## Cómo ver los informes HTML

GitHub muestra el código fuente de los `.html`, no la página renderizada. Para verlos, descarga el `.html` junto con su carpeta `_files` y ábrelo en el navegador. Para las actividades 1 y 2 es más rápido abrir el PDF, que GitHub muestra directamente.
