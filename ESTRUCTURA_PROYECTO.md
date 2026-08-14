# Guía del Proyecto LaTeX de Tesis (EPN)

Este documento explica la función de cada archivo dentro del proyecto y sirve como guía para saber **dónde realizar cambios** según lo que necesites modificar. Recientemente, el proyecto fue actualizado para incorporar estrictamente los estilos de la **Plantilla Proyecto Integrador EPN 2016** (clase `report` 11pt, tipografía Arial, títulos en mayúsculas, etc.), pero manteniendo la arquitectura modular.

---

## 📂 1. Descripción de Archivos del Proyecto

| Archivo / Carpeta | Tipo | Descripción |
| :--- | :--- | :--- |
| **`0Tesis.tex`** | 🌟 Principal / Orquestador | Es el archivo maestro del proyecto. Define los datos generales (Título, Autor, Director), configura la clase base (`\documentclass[11pt,a4paper]{report}`) e incluye todos los capítulos en orden. **Es el archivo que se compila para generar el PDF final.** |
| **`tesis-epn.sty`** | 🎨 Estilo Institucional | Archivo que concentra **toda la apariencia** del documento. Controla márgenes (`geometry`), tipografía Arial (`helvet`), formato de la portada (Facultad, Proyecto Previo, etc.), certificación, declaratoria, encabezados/pies de página (`fancyhdr`), y el formato exacto de los títulos (`titlesec`). |
| **`Capitulos/`** | 📂 Carpeta de Contenido | Contiene los archivos `.tex` de cada capítulo de manera modular para evitar que `0Tesis.tex` se vuelva gigante y difícil de leer. |
| **`Capitulos/00Resumen.tex`** | 📄 Sub-documento | Contiene el Resumen (*Abstract*) en español e inglés. |
| **`Capitulos/01Introduccion.tex`** | 📄 Sub-documento | Contiene el Capítulo 1 (Introducción, planteamiento del problema, objetivos, etc.). |
| **`comandos.tex`** | 🛠️ Macros y Atajos | Define comandos personalizados matemáticos y entornos (teoremas, definiciones, ejemplos). |
| **`bibTesis.bib`** | 📚 Bibliografía (BibTeX) | Base de datos donde se registran los libros, artículos y fuentes que vas a citar en el documento. |
| **`apalike-es.bst`** / **`plain-es.bst`** | ⚙️ Formato de Citas | Definen cómo se formatean visualmente las referencias bibliográficas al final del documento. |

---

## 🗺️ 2. ¿Dónde voy si quiero hacer una modificación?

### A. Modificar mis Datos Personales o de la Tesis (Título, Director, Correo)
- **¿Dónde voy?** ➡️ [0Tesis.tex](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/0Tesis.tex)
- **Líneas a cambiar:**
  Busca los comandos `\titulo{...}`, `\carrera{...}`, `\autor{...}`, `\correoautor{...}`, `\director{...}` en las primeras líneas. Lo que cambies aquí se reflejará automáticamente en la portada, certificación y declaración.

### B. Modificar Apariencia (Márgenes, Interlineado, Tamaño de Letra, Títulos)
- **¿Dónde voy?** ➡️ [tesis-epn.sty](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/tesis-epn.sty)
- **¿Qué cambiaría?**
  - **Márgenes:** Busca `\RequirePackage[...]{geometry}`.
  - **Interlineado:** Busca `\linespread{1.5}` y modifícalo si necesitas más o menos espacio.
  - **Títulos:** En la sección `% --- Formato de Títulos`, puedes alterar `\titleformat{\chapter}` para cambiar cómo lucen los títulos principales (si quieres quitar las mayúsculas, borrarías `\MakeUppercase`).
  - **Portada:** Si la facultad cambia de nombre o el tipo de documento cambia, busca el comando `\portadilla` dentro de este archivo y modifica el texto estático.

### C. Escribir o Modificar el Contenido de los Capítulos
- **¿Dónde voy?** ➡️ Carpeta **`Capitulos/`**
- **Cómo trabajar:**
  Simplemente abre el archivo `.tex` correspondiente al capítulo que deseas editar (por ejemplo, [Capitulos/01Introduccion.tex](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/Capitulos/01Introduccion.tex)) y escribe tu texto con normalidad. Los estilos institucionales se aplicarán automáticamente gracias a la orquestación en `0Tesis.tex`.

### D. Agregar un Nuevo Capítulo (ej. Marco Teórico, Metodología)
1. Crea un nuevo archivo en la carpeta `Capitulos/`, por ejemplo `02MarcoTeorico.tex`.
2. Escribe tu capítulo comenzando obligatoriamente con el comando `\chapter{Marco Teórico}`.
3. Regresa a [0Tesis.tex](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/0Tesis.tex) y agrega la línea en el lugar donde desees que aparezca:
   ```latex
   \include{Capitulos/02MarcoTeorico}
   ```

### E. Agregar Citas y Fuentes Bibliográficas
- **¿Dónde voy?** ➡️ [bibTesis.bib](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/bibTesis.bib)
- **Ejemplo:** Agrega la fuente en formato BibTeX en el archivo. Luego, dentro del capítulo que estés escribiendo, añade el comando `\cite{clave}` para que LaTeX genere el número en el texto y agregue el libro a las "Referencias Bibliográficas" finales.

### F. Crear Atajos Matemáticos o Entornos Especiales
- **¿Dónde voy?** ➡️ [comandos.tex](file:///c:/Users/Aleks/Carrera/TIC/Desarrollo/comandos.tex)
- **Ejemplo:** Si repites mucho una fórmula compleja o un estilo, añades aquí un `\newcommand`. Esto permite tener tu código más limpio en los capítulos.

---

## 💡 Resumen Rápido de Flujo de Trabajo

1. **Estructura y Textos Institucionales:** Si es configuración visual o portada ➡️ `tesis-epn.sty`.
2. **Estructura Global y Datos:** Si es compilar, incluir capítulos o tus datos ➡️ `0Tesis.tex`.
3. **Escritura Pura:** Si es redactar la tesis ➡️ `Capitulos/`.
4. **Guardar y Compilar:** Siempre compila ejecutando `pdflatex 0Tesis.tex` (o dejando que tu editor LaTeX compile ese archivo maestro).
