Contexto de las prácticas, objetivos y desarrollo del trabajo. Para el detalle de cada análisis, consulta [[Flujo de trabajo]] y [[Resultados principales]].

## Ficha de las prácticas

| | |
|---|---|
| **Alumno** | David Valcárcel Herrera |
| **Tutor de empresa** | Federico López Moya |
| **Supervisión diaria** | Miguel Rodrigo Valverde Urrea |
| **Lugar** | Laboratorio de Fitopatología, Departamento de Ciencias del Mar y Biología Aplicada, Universidad de Alicante (Edificio Polivalente II – EIDUA) |
| **Periodo** | Julio de 2025, de lunes a viernes |
| **Horario habitual** | De 10:00 a 16:30 h |
| **Herramientas** | R, Quarto, RStudio y G*Power |

## El laboratorio

El personal investigador del Laboratorio de Fitopatología trabaja en proyectos de investigación sobre el comportamiento de plantas y árboles frente a enfermedades y plagas. El laboratorio cuenta con aparatos de medida y equipos de criogenización para estudios de botánica. Las tres actividades de estas prácticas usan datos reales de bioensayos de este ámbito.

## Objetivo

Familiarizarse con la aplicación práctica de técnicas de análisis de datos a bioensayos:

- **Modelos clásicos y generalizados**: ANOVA, modelos lineales (LM), modelos lineales generalizados (GLM) y modelos mixtos (LMM y GLMM).
- **Aprendizaje no supervisado**: análisis de componentes principales (PCA) y análisis de clústeres.
- **Interpretación**: procesar, transformar e interpretar datos biológicos y devolver conclusiones útiles a los investigadores.

## Las actividades

| Actividad | Datos | Qué se pedía |
|---|---|---|
| **1 · Germinación de esporas** | Ensayo de laboratorio con 9 tratamientos a 8 y 24 h | Explicar la diferencia entre *data science* y *data analysis*, explicar el poder estadístico, calcular el tamaño de muestra y comparar tratamientos para encontrar la dosis óptima. |
| **2 · Capturas de insectos** | Conteos con un control, dos tratamientos y su mezcla | Comparar tratamientos con ANOVA y repasar qué GLM conviene para datos de conteo. |
| **3 · Eficacia de insecticidas** | Ensayo de semicampo en Italia, campañas 2017 y 2018 | Informe para la Universidad de Bari sobre la eficacia y la persistencia de ISOCLAST (sulfoxaflor) y otros insecticidas contra *Philaenus spumarius*, vector de *Xylella fastidiosa*. |

Las actividades 1 y 2 sirvieron de repaso y se completaron en unos ocho o nueve días. La Actividad 3 fue la más extensa e importante. Inicialmente se había previsto un análisis de RNAseq, pero se sustituyó por el informe para la Universidad de Bari porque encajaba mejor en el tiempo de las prácticas. Por ser para investigadores extranjeros, el informe final y la presentación de la Actividad 3 están en inglés.

## Desarrollo de las prácticas

- **Primer día**: reunión con el tutor y el supervisor para plantear el trabajo.
- **Inicio de cada actividad**: el supervisor explicaba el experimento desde el punto de vista biológico y los conceptos estadísticos necesarios, algunos más avanzados que los de las asignaturas de análisis de datos.
- **Trabajo diario**: el análisis se programaba de forma autónoma en cuadernos de Quarto. Después se explicaban el código y la interpretación al supervisor, de ahí las anotaciones que hay en el código.
- **Seguimiento de la Actividad 3**: cada cinco a siete días se enviaba el avance del informe junto con la presentación que se iba construyendo.
- **Otras tareas del laboratorio**: abrir y cerrar el laboratorio en los días de reuniones del personal, recoger paquetes y ayudar a guardar viales en cajas criogénicas.

## Materiales y métodos

El trabajo se hizo con un ordenador personal. Todo el código está en R, organizado en cuadernos de Quarto, que generan informes reproducibles en HTML y PDF. El análisis de poder de la Actividad 1 se comprobó también con G*Power. De forma puntual se consultaron herramientas de inteligencia artificial para dudas de programación, con el visto bueno del supervisor, que valoraba sobre todo el análisis y su interpretación.

Los paquetes de R y cómo reproducir los análisis se detallan en [[Requisitos]].

## Valoración

- **Aprendizaje**: las prácticas mostraron cómo trabaja un analista de datos en un laboratorio de biología, con aplicación internacional en un ensayo de semicampo. Sirvieron para repasar ANOVA y GLM y para aprender modelos mixtos, factores anidados, modelos ponderados y técnicas no supervisadas.
- **Herramientas**: Quarto resultó más cómodo que otros cuadernos para informes reproducibles.
- **Dificultades**: la carga de trabajo fue alta respecto a los conocimientos de partida y exigió autonomía en los días de reuniones. En la Actividad 3 hubo que corregir al final un etiquetado de colores cruzado entre años.
- **Balance**: muy positivo, con un buen ambiente de trabajo y atención diaria del supervisor.
