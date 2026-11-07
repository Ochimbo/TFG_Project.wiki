# Cómo compilar la memoria

La memoria está en LaTeX en `Documentation/Docu_Final/Memoria/Latex_Memoria/`. Un solo comando genera el PDF y el .docx.

```bash
./compilar.sh
```

Genera `Memoria_TFG_Kiara_Rodriguez_Uribe.pdf` (con Tectonic) y `Memoria_TFG_Kiara_Rodriguez_Uribe.docx` (con Pandoc). El .docx es el que se sube al Drive para que lo comenten las directoras.

## Requisitos

- [Tectonic](https://tectonic-typesetting.github.io/): compila el LaTeX y descarga solo los paquetes que faltan.
- [Pandoc](https://pandoc.org/) 3 o posterior: exporta a .docx.
- Python 3: solo para regenerar la plantilla de estilos del .docx.

## Ficheros

| Fichero | Qué hace |
|---|---|
| `main.tex` | Texto de la memoria |
| `bibliografia.bib` | Bibliografía (estilo IEEE) |
| `imagenes/` | Imágenes, en subcarpetas por capítulo (logos, mockups, especificación…) |
| `docx/plantilla.docx` | Estilos del .docx: fuentes, márgenes, tablas y número de página |
| `docx/crear_plantilla.py` | Regenera la plantilla; solo hace falta si se cambian los estilos |
| `docx/memoria.lua` | Filtro de Pandoc: portada, índice, saltos de página, numeración de tablas y figuras, y fondo verde de lo revisado |

## Marcar apartados revisados

Lo que ya han revisado las directoras se rodea con el entorno `revisado`. Sale con fondo verde y una franja que dice que no hace falta revisarlo, igual en el PDF que en el .docx:

```latex
\chapter{Gestión económica}
\begin{revisado}
...
\end{revisado}
```

Para ocultar todas las marcas (por ejemplo, en la entrega final), cambiar a `0` esta línea del principio de `main.tex`:

```latex
\newcommand{\mostrarterminados}{1}
```

## Limitaciones conocidas del .docx

- El diagrama de Gantt solo sale en el PDF, porque Pandoc no dibuja TikZ.
- Las imágenes deben estar en PNG o JPG; Word no muestra bien las imágenes en PDF ni SVG.
- Al abrir el .docx, Word pregunta si quiere actualizar los campos: aceptar añade los números de página al índice.

## Diagramas

Los diagramas de la memoria se generan con scripts de Python en `trabajo_en_curso/generadores/`. Para cambiar uno, se edita su script y se vuelve a ejecutar:

| Script | Diagrama |
|---|---|
| `gen_mockups.py` | Mockups de los tres paneles |
| `gen_casos_uso.py` | Diagrama de casos de uso |
| `gen_modelo_conceptual.py` | Modelo conceptual |
| `gen_arquitectura.py` | Arquitectura general |
