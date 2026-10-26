Requisitos

Lo necesario para abrir, ejecutar y modificar los análisis del proyecto.

## Software

| Programa | Versión | Para qué |
|---|---|---|
| **R** | ≥ 4.0; el proyecto se desarrolló con R 4.4 | Todos los análisis |
| **Quarto** | Opcional; los informes se generaron con Quarto 1.7 | Convertir los cuadernos `.qmd` en informes HTML o PDF |
| **RStudio** | Opcional | Editar y ejecutar los cuadernos de forma cómoda |
| **G*Power 3.1** | Opcional | Comprobar el análisis de poder de la Actividad 1 |

## Paquetes de R

Paquetes: readxl, pwr, car, MASS, DHARMa, betareg, statmod, fitdistrplus, multcomp, emmeans, multcompView, ggplot2, etc. Este es el detalle por actividad:

| Actividad | Paquetes |
|---|---|
| **1 · Germinación** | `pwr`, `Superpower`, `car`, `DescTools`, `MASS`, `FSA`, `rcompanion`, `multcompView`, `dplyr`, `ggplot2` |
| **2 · Capturas** | `readxl`, `pwr`, `car`, `MASS`, `DHARMa`, `multcomp`, `emmeans`, `multcompView`, `ggplot2` |
| **3 · Insecticidas** | `readxl`, `dplyr`, `tidyr`, `lme4`, `lmerTest`, `nlme`, `glmmTMB`, `betareg`, `statmod`, `fitdistrplus`, `MASS`, `DHARMa`, `goftest`, `MuMIn`, `emmeans`, `multcomp`, `multcompView`, `PMCMRplus`, `brms`, `rstan`, `cluster`, `factoextra`, `transport`, `lattice`, `ggplot2`, `knitr`, `kableExtra`, `webshot2` |

Para instalarlos todos de una vez:

```r
install.packages(c(
  "readxl", "dplyr", "tidyr", "ggplot2", "lattice",
  "pwr", "Superpower", "car", "DescTools", "MASS",
  "FSA", "rcompanion", "multcomp", "multcompView", "emmeans",
  "DHARMa", "lme4", "lmerTest", "nlme", "glmmTMB", "betareg", "statmod",
  "fitdistrplus", "goftest", "MuMIn", "PMCMRplus",
  "cluster", "factoextra", "transport",
  "knitr", "kableExtra", "webshot2"
))
# Solo para el modelo bayesiano de la Actividad 3 (necesita un compilador de C++):
install.packages(c("rstan", "brms"))
```

## Cómo reproducir los análisis

1. **Clona o descarga** el repositorio.
2. **Corrige la ruta de los datos.** Los cuadernos leen los datos con rutas absolutas del ordenador original, del tipo `C:/Users/dvalh/Desktop/...`. Cámbialas por rutas relativas:

   ```r
   # Actividad 1 (ACTIVIDAD1.qmd y actividad1.R)
   farmaco <- read.table("estudiofarmaco.txt", sep = "\t", header = TRUE)

   # Actividad 2 (ACTIVIDAD2.qmd y ACTIVIDAD2_sinquarto.R)
   insectos <- read_xlsx("capturas_insectos_.xlsx")
   ```

3. **Ejecuta el cuaderno** en RStudio o genera el informe desde la carpeta de la actividad:

   ```bash
   quarto render ACTIVIDAD1.qmd
   ```

4. **Sin Quarto**, ejecuta los scripts `actividad1.R` o `ACTIVIDAD2_sinquarto.R` en R.

> **Actividad 3.** Los datos de la Universidad de Bari son confidenciales y no están en el repositorio, por lo que el informe no se puede volver a generar. El código completo y las salidas que no revelan datos se pueden consultar en `ACTIVIDAD3.html`.

## Ver la web en local

La web de `docs/` no necesita instalación ni servidor: basta con abrir `docs/index.html` en un navegador. La versión publicada está en [dvalher00.github.io/PracticasLabBio](https://dvalher00.github.io/PracticasLabBio/).
