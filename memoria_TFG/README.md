# Memoria del TFG

Fuentes LaTeX de la memoria *Diseño e implementación del motor cinemático y
navegación de un robot hexápodo en ROS 2*. El PDF compilado se versiona como
`main.pdf`.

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

Los archivos auxiliares de LaTeX no se versionan.

## Estructura

```text
main.tex      Paquetes, formato, encabezado, pie y orden de los capítulos
portada/      Portadas naranja y blanca, y logotipos de la ETSIT
pre/          Resumen, agradecimientos y lista de acrónimos
capitulos/    Un directorio por capítulo y otro para los anexos, con sus figuras
biblio.bib    Bibliografía en BibTeX (estilo unsrt)
```

## Notas

- El título del trabajo aparece en `portada/portadaNaranja.tex`,
  `portada/portadaBlanca.tex` y en el pie de página definido con
  `\fancyfoot` en `main.tex`. Si cambia, hay que actualizar los tres.
- Solo se incluyen en la bibliografía las entradas de `biblio.bib` citadas con
  `\cite{...}`.
