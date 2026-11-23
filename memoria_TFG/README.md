# Memoria del TFG

Fuentes LaTeX de la memoria *Diseño e implementación del motor cinemático y
navegación de un robot hexápodo en ROS 2*.

El trabajo documenta la modernización de un PhantomX Mark III: la electrónica
de control basada en ESP32, el motor cinemático y de locomoción, y su integración
con ROS 2 sobre una Raspberry Pi.

[Consultar la memoria en PDF](main.pdf).

## Compilación

Se necesita TeX Live con `pdflatex`, `bibtex` y `latexmk`. En Debian o Ubuntu:

```bash
sudo apt install latexmk texlive-latex-extra texlive-lang-spanish \
    texlive-fonts-extra texlive-pictures
```

```bash
cd memoria_TFG
latexmk -pdf main.tex
```

La compilación genera el documento `main.pdf`.

## Estructura

```text
main.tex      Documento principal
main.pdf      Memoria en PDF
portada/      Portadas, datos del trabajo y logotipos de la ETSIT
pre/          Resumen, agradecimientos y lista de acrónimos
capitulos/    Contenido de la memoria, anexos y figuras
biblio.bib    Bibliografía en BibTeX (estilo unsrt)
```
