Guía rápida de assets

- Cover:
  Coloca la imagen de portada en `assets/images/cover/` y reemplaza `cover-placeholder.svg` por el archivo que quieras (por ejemplo `portada.jpg`). Asegúrate de mantener el mismo nombre si no quieres editar `index.html`.

- Fotos por año (carruseles):
  Carpeta 2023: `assets/images/2023/`
  Carpeta 2024: `assets/images/2024/`
  Carpeta 2025: `assets/images/2025/`

  Para agregar una foto a un carrusel, añade un nuevo elemento dentro del `div.slides` correspondiente en `index.html`:

  <div class="slide"><img src="assets/images/2023/tu-foto.jpg" alt="2023 - foto"></div>

- Texto y secciones: puedes editar `index.html` y completar los textos dentro de las tarjetas y dedicatorias.

- Colores: la paleta usada en `index.html` proviene de la imagen que compartiste; puedes ajustar las variables CSS en el `:root` si quieres cambiar tonos.

Si quieres que cree thumbnails, efectúe optimización de imágenes o agregar navegación automática para los carruseles, dime y lo añado.