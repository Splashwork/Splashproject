# Recreativos Bilma

Página de juegos de Bilma, publicada con GitHub Pages. La portada (`index.html`) muestra los juegos en cuadritos; al pulsar uno se abre el juego en la misma web.

## Juegos

- **Pueblo Muerto** — `pueblo-muerto/index.html`. Shooter en primera persona contra zombis, para PC con teclado y ratón.

## Cómo añadir un juego nuevo

1. Crea una carpeta con el nombre del juego en minúsculas y guiones, por ejemplo `mi-juego/`.
2. Dentro, guarda el juego como `index.html`. Si el juego es un solo archivo HTML, basta con copiarlo ahí con ese nombre.
3. En la portada (`index.html` de la raíz), copia el bloque de un cuadrito (`<a class="tile" ...>...</a>`) y cambia:
   - el enlace: `href="mi-juego/"`
   - la ilustración del cuadrito (un dibujo SVG propio, sin imágenes de terceros)
   - el nombre del juego y su frase corta
4. Sube los cambios a GitHub. En un minuto o dos, GitHub Pages actualiza la web sola.

## Notas

- Todo funciona con rutas relativas, sin archivos externos ni analíticas.
- Cada juego vive en su carpeta, así que actualizar uno no toca los demás.
