<div align="center">

<h1>Índice de Vulnerabilidad Social</h1>

<p>
Manual digital para el cálculo y análisis geoestadístico del <strong>Índice de Vulnerabilidad Social (IVS)</strong>.
</p>

<p>
  <img src="https://img.shields.io/badge/Quarto-Book-447099?logo=quarto&logoColor=white" alt="Quarto">
  <img src="https://img.shields.io/badge/IVS-Vulnerabilidad%20Social-2A9D8F" alt="IVS">
  <img src="https://img.shields.io/badge/INEGI-CPV%202020-6C757D" alt="INEGI CPV 2020">
</p>

</div>

## Descripción

Este repositorio contiene un **manual digital desarrollado como parte del curso _Algoritmos para el Análisis y Predicción de Datos Fisiológicos_**, orientado al estudio y aplicación del **Índice de Vulnerabilidad Social (IVS)**. 

El IVS es una medida compuesta que permite evaluar el grado de vulnerabilidad de una población a partir de diferentes condiciones sociales y socioeconómicas, y puede utilizarse como apoyo para identificar áreas con mayores necesidades o riesgos. En este proyecto se presenta una aproximación para determinar el **IVS a nivel de manzana**, asociándolo con su clave geográfica y utilizando información del **Censo de Población y Vivienda 2020 del INEGI**. La metodología permite clasificar la vulnerabilidad en distintos niveles y representarla mediante mapas, facilitando el análisis y la comparación entre diferentes zonas de estudio.

## 🎯 Objetivo

Determinar el **Índice de Vulnerabilidad Social a nivel de manzana**, asociándolo con su clave geográfica en distintas regiones de estudio.

La vulnerabilidad se clasifica en cinco niveles: `Muy baja` · `Baja` · `Media` · `Alta` · `Muy alta`

También se identifican áreas donde la información disponible no permite realizar una clasificación precisa.

## 🧭 Contenido del manual

El material está organizado como un libro digital desarrollado con **Quarto**.

| Sección | Contenido |
| --- | --- |
| **Presentación y resumen** | Contexto general y alcance del proyecto |
| **Introducción** | Concepto y utilidad del Índice de Vulnerabilidad Social |
| **Antecedentes** | Referentes nacionales e internacionales relacionados con vulnerabilidad social |
| **Objetivo** | Propósito del análisis |
| **Datos** | Fuentes de información empleadas |
| **Método** | Construcción de la clave geográfica, selección de indicadores, ponderación y clasificación |
| **Resultados** | Casos de uso en Michoacán, Nogales y Ensenada |
| **Referencias** | Fuentes bibliográficas utilizadas |

## 📊 Datos y metodología

<p align="center">
  <img src="images/Resumen_metodo.jpeg"
       alt="Resumen del método para el cálculo del Índice de Vulnerabilidad Social"
       width="600">
</p>

La fuente principal de información corresponde a los **datos abiertos del Censo de Población y Vivienda 2020 del INEGI**, específicamente información asociada con Áreas Geoestadísticas Básicas (AGEB).

La aproximación metodológica toma como referencia el *Atlas de vulnerabilidad hídrica en México ante el cambio climático* del Instituto Mexicano de Tecnología del Agua (IMTA).

El proceso general incluye:

1. construcción de la clave geográfica (`CVEGEO`);
2. selección de indicadores;
3. ingeniería de variables;
4. ponderación por dimensión;
5. cálculo y definición de umbrales de vulnerabilidad;
6. asignación de valores por indicador o dimensión;
7. obtención del IVS global.

## 🗺️ Casos de estudio

El proyecto presenta aplicaciones del IVS en tres regiones de México.

<table>
  <tr>
    <td align="center" width="33%">
      <strong>Michoacán</strong><br><br>
      <img src="images/MapaMichoacan2.png"
           alt="Mapa de vulnerabilidad social en Michoacán"
           width="95%">
    </td>
    <td align="center" width="33%">
      <strong>Nogales, Sonora</strong><br><br>
      <img src="images/MapaEtiquetas.png"
           alt="Mapa de vulnerabilidad social en Nogales, Sonora"
           width="95%">
    </td>
    <td align="center" width="33%">
      <strong>Ensenada, Baja California</strong><br><br>
      <img src="images/MapaEnsenadaPuntaBanda.png"
           alt="Mapa de vulnerabilidad social en Ensenada, Baja California"
           width="95%">
    </td>
  </tr>
</table>

## 📂 Estructura del proyecto

```text
Social-Vulneravility-Index/
├── images/                     # Diagramas y mapas utilizados en el manual
├── docs/                       # Sitio HTML generado
├── index.qmd                   # Presentación
├── summary.qmd                 # Resumen
├── intro.qmd                   # Introducción
├── antecedentes.qmd            # Antecedentes
├── objetivo.qmd                # Objetivo
├── datos.qmd                   # Fuentes de datos
├── metodo.qmd                  # Metodología
├── resultados_michoacan.qmd    # Caso de estudio: Michoacán
├── resultados_nogales.qmd      # Caso de estudio: Nogales
├── resultados_ensenada.qmd     # Caso de estudio: Ensenada
├── references.qmd              # Referencias
├── references.bib              # Bibliografía
├── _quarto.yml                 # Configuración del libro
├── styles.css                  # Estilos del sitio
└── README.md
