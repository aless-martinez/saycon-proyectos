# SAYCON — Ingeniería en acción
Sitio estático (HTML, CSS y JavaScript) con galería filtrable, fotografías ampliables y vídeo vertical MP4. No requiere Node.js, dependencias, servidor de aplicaciones ni claves.

## Publicación en GitHub Pages
1. Crea un repositorio público, por ejemplo `saycon-proyectos`.
2. Descomprime el ZIP y sube los archivos y la carpeta `assets` directamente a la raíz del repositorio, de modo que `index.html` quede en la raíz.
3. En Settings → Pages → Build and deployment, elige Deploy from a branch, rama `main` y carpeta `/(root)`. Guarda.
4. Copia la URL que GitHub Pages muestra cuando termina de publicarse. Ábrela desde un móvil y comprueba imágenes y vídeo.
5. Genera el QR usando esa URL pública definitiva; no uses la URL del repositorio ni de los archivos individuales.

La URL será del tipo `https://TU-USUARIO.github.io/saycon-proyectos/` (solo ejemplo). Todos los recursos locales usan rutas relativas para funcionar en repositorios de proyecto. El vídeo está incluido en `assets/saycon-portafolio.mp4`.

## Actualización
Para incorporar trabajos nuevos, añade las imágenes a `assets` y un artículo del mismo formato al bloque `#gallery` de `index.html`. Actualiza el número inicial de fotografías. Conserva la URL pública para no tener que reimprimir los QR.

Las fotografías y los datos del portafolio se harán públicos: confirma antes la autorización de publicación, especialmente del personal y las instalaciones de clientes. No se han incluido nombres de clientes, capacidades no confirmadas, documentos internos ni datos personales del listado de personal.
