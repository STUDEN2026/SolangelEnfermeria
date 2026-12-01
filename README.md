# Latidos Pediátricos · Portal de Enfermería Pediátrica

Portal académico de **Solangel Posada** sobre enfermería pediátrica con orientación a cardiología.
Todo está en **una sola carpeta** (sin subcarpetas). Solo HTML, CSS y JavaScript: no necesita Node, servidor ni base de datos.

## Subir a GitHub Pages (sin crear carpetas)
1. Descomprime el ZIP.
2. En github.com crea un repositorio nuevo (público), por ejemplo `portal-enfermeria`.
3. Pulsa **Add file > Upload files**, abre la carpeta descomprimida y arrastra **todos los archivos** (no la carpeta). Pulsa **Commit changes**.
4. Ve a **Settings > Pages**. En *Branch* elige `main` y `/ (root)`, y pulsa **Save**.
5. En 1 o 2 minutos el sitio aparece en `https://TU-USUARIO.github.io/portal-enfermeria/`.

Si GitHub no acepta tantos archivos de una vez, súbelos en dos tandas. Ningún archivo supera el límite de 25 MB de la subida por navegador.

## Qué hay en la carpeta
- `index.html`: todo el sitio (diseño, contenido, algoritmos, diagramas, buscador y visor).
- `favicon.svg`, `favicon.ico`: ícono del sitio.
- `Enfermeria_pediatrica.pdf`, `Enfermeria-pediatrica-oncologica.pptx`, `Triptico_anemia_infantil.pdf`, `lactancia_materna.pdf`: archivos originales para descargar.
- `Enfermeria-pediatrica-oncologica.pdf`: versión PDF de la presentación PPTX.
- `img-*.jpg`: imágenes de cada página/diapositiva que usa el visor (así se leen en móvil y en computadora sin descargar nada).
- `video_educativo.mp4`, `poster.jpg`: video y su portada.

## Notas
- No se entregaron documentos Word; la biblioteca contiene lo que sí se recibió (2 presentaciones, 1 tríptico y 1 infografía).
- La descripción del video se basó en lo que se ve en las imágenes. Edita ese texto en `index.html` (busca «Video de clase proporcionado») cuando confirmes el tema.
- En la diapositiva 1 de «Enfermería pediátrica» se ocultó en la imagen del visor el número de cédula. El PDF original descargable lo conserva: si el repositorio es público, considera subir una versión sin ese dato.
- Los algoritmos no incluyen dosis ni valores clínicos; remiten a la tabla de referencia por edad del protocolo institucional. Contenido educativo.
- Verifica la edición y el enlace de las referencias de la bibliografía antes de entregar.
- Para probar localmente basta con abrir `index.html` en el navegador.
