# TA-IND-04 — Urbina Romero Isaías Abraham

Informe técnico individual (Aplicaciones Distribuidas, ISR-701, Unidad 4):
análisis de rendimiento paralelo (Ley de Amdahl, Karp-Flatt) aplicado al PFC
**Laboratorios Informáticos**, a partir de los datos de la práctica grupal
PE-U4.

## Identificación

- Universidad: Universidad Técnica Estatal de Quevedo
- Facultad: Ciencias de la Computación — Carrera de Ingeniería de Software
- Asignatura: Aplicaciones Distribuidas (ISR-701) — Unidad 4
- Estudiante: Urbina Romero Isaías Abraham
- Equipo de PE-U4: Equipo B (Lozano Morales José Alejandro, Sánchez Pilaloa Andy Paul, Urbina Romero Isaías Abraham)
- PFC de referencia: FUVV — Laboratorios Informáticos (dominio SCLI)
- Transformación declarada como foco individual: **T1 — Filtrado por condición compuesta**

## Origen y trazabilidad de los datos

- Repositorio de PE-U4 (equipo B): <https://github.com/JoseLozanoMorales/pe-u4-spark-equipo-b>
- Commit declarado: `a3941fabe94c9c1fb5f1dbb9de993bcb6bbde630`
- Plataforma: Google Colab — PySpark 3.5.0 — dataset sintético SCLI (520 000 solicitudes de reserva)
- El escalado individual de T1 (N=1,2,4) se generó ejecutando
  `notebooks/EJECUTAR_EN_COLAB.ipynb` del repositorio del equipo hasta la
  celda 4, más una celda propia que generaliza la función
  `medir_escalado_t3` del equipo a cualquier transformación. Los resultados
  crudos están en `datos/tiempos_base.csv`.

## Estructura del repositorio

```
ta-ind-04-urbina/
├── README.md
├── LICENSE
├── docs/
│   ├── TA_IND_04_Informe.tex
│   ├── TA_IND_04_Informe.pdf
│   └── references.bib
├── datos/
│   └── tiempos_base.csv
└── figuras/
    └── fig_speedup.png
```

## Instrucciones EXACTAS de compilación

Requiere una distribución LaTeX completa (TeX Live o MikTeX) con `biblatex`,
`biber`, `siunitx`, `booktabs`, `tikz` y el idioma `babel-spanish`. En Overleaf
basta con abrir `docs/TA_IND_04_Informe.tex` como archivo principal.

En línea de comandos, desde `docs/`:

```bash
pdflatex TA_IND_04_Informe.tex
biber TA_IND_04_Informe
pdflatex TA_IND_04_Informe.tex
pdflatex TA_IND_04_Informe.tex
```

Las cuatro pasadas son necesarias: la primera genera las referencias
cruzadas y el archivo `.bcf` para biber; `biber` resuelve la bibliografía
IEEE; las dos últimas pasadas de `pdflatex` fijan definitivamente los
números de sección/tabla/figura y la lista de referencias. El PDF resultante
(`TA_IND_04_Informe.pdf`) debe quedar commiteado en `docs/` junto al `.tex`.

## Verificación previa a la entrega

- [ ] El repositorio es público y abre en modo anónimo (sin sesión iniciada).
- [ ] La secuencia de compilación de este README se probó clonando el repo en una carpeta limpia.
- [ ] El PDF compilado está commiteado en `docs/`.
- [ ] El PDF de una página para el LMS (`TA-IND-04_UrbinaIsaias.pdf`) trae la URL de este repositorio en un solo renglón.
