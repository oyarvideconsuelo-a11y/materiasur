# Materia Sur

Las industrias de cada país de Latinoamérica, puestas en mapa histórico, social, cultural y político.

Sitio web de un proyecto de investigación de la cátedra de Historia del Diseño Industrial (FADU-UBA). Hecho solo con HTML y CSS, sin JavaScript, y publicado con GitHub Pages.

Sitio: https://oyarvideconsuelo-a11y.github.io/materiasur/
Contacto: soporte.materiasur@gmail.com

## Páginas

| Archivo | Qué es |
|---|---|
| `index.html` | Inicio: portada con imágenes en movimiento, tira de industrias y manifiesto |
| `galeria.html` | Galería de productos; cada foto abre su ficha |
| `ficha-<nombre>.html` | Una ficha por producto (9 en total) |
| `lineadetiempo.html` | Políticas públicas y eventos históricos por década (1950–2020) y por país |
| `mapainteractivo.html` | Mapa de Google My Maps incrustado a todo el ancho |
| `cabecera.html` | Plantilla de la barra superior, para copiar igual en cada página (no se publica como página) |

## Estructura del repositorio

```
index.html
galeria.html
lineadetiempo.html
mapainteractivo.html
ficha-*.html
cabecera.html
stylesheet.css
img/
  galeria/    fotos de los productos (9)
  hero/       imágenes de la portada (hero-01.jpg … hero-18.jpg)
  banderas/   banderas SVG de los 20 países
.github/workflows/static.yml    publicación en GitHub Pages
```

Los HTML buscan las imágenes en `img/…`: si se mueven o se renombran, hay que actualizar la ruta en el HTML.

## Hoja de estilos

Hay una sola hoja para todo el sitio: `stylesheet.css`. No se cargan otras.

| Sección | Contenido |
|---|---|
| 01 | Base |
| 02b | Barra superior fija y pie |
| 10 | Inicio |
| 20 | Galería |
| 21 | Ficha de producto |
| 30 | Línea de tiempo |
| 40 | Mapa interactivo |

Color `#E40060`, fondo blanco, tipografía Archivo (Montserrat solo en la línea "fecha · tipo" de la línea de tiempo). Las fuentes se cargan desde Google Fonts.

## Cómo agregar un producto

1. Subir la foto a `img/galeria/` (por ejemplo `nombre-del-producto.jpg`).
2. Copiar una `ficha-*.html` existente como `ficha-nombre-del-producto.html` y completar los datos que se conocen. Los datos que no se tienen no se muestran.
3. Agregar un `<li class="galeria-item">` en `galeria.html` con el enlace a la ficha y la imagen (con `alt`, `width` y `height`).

## Cambiar el mapa

En `mapainteractivo.html`, cambiar el valor de `mid=` en el `src` del iframe por el del nuevo My Maps. El mapa tiene que estar compartido como "cualquier persona con el enlace puede ver".

## Ver el sitio en tu computadora

Abrir `index.html` en el navegador. No hace falta instalar nada.

## Publicación

Cada vez que se sube un cambio a la rama `main`, GitHub Actions publica el repositorio completo en GitHub Pages (`.github/workflows/static.yml`).

## Pendientes

- Crear la página de información legal (hoy el pie muestra "Información legal" como texto, sin enlace).
- Validar con la cátedra las entradas y fechas de la línea de tiempo y las identificaciones de algunos productos.
- Fuente y derechos de imagen de las fotos de la galería y de la portada.
- Reemplazar el borrador del manifiesto por el texto de la cátedra.
