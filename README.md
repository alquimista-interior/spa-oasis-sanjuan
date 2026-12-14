# Oasis Spa · sitio web

Página de un solo archivo para Oasis Spa (Desamparados, San Juan). Todos los botones abren WhatsApp (264 570-1678) con un mensaje según el servicio, circuito o promoción.

## Estructura

```
index.html             La página. Los datos editables están al principio, en DATOS_OASIS_SPA.
assets/css/oasis.css   Estilos ya compilados (Tailwind 4).
assets/img/            Logo, fotos e ilustraciones.
assets/video/          Video de portada (sin sonido, en loop, con botón de pausa).
tailwind/entrada.css   Fuente de los estilos, solo para regenerar oasis.css.
```

## Cambiar precios, textos o mensajes

Abrí `index.html` y buscá `const DATOS_OASIS_SPA`. Ahí están el número de WhatsApp, los servicios, circuitos, rituales, promociones, dirección, horarios y fotos. Cambiá el texto entre comillas y guardá. No hace falta regenerar los estilos para esto.

Para cambiar el video de portada, reemplazá `assets/video/portada.mp4` (vertical 3:4, sin sonido, idealmente menos de 4 MB). Para volver al logo, poné `heroPrincipal: null`.

Para cambiar una foto, reemplazá el archivo en `assets/img/` usando el mismo nombre.

## Publicar en GitHub Pages

1. Creá un repositorio en GitHub (por ejemplo `oasis-spa`). En cuentas gratuitas, GitHub Pages publica solo repositorios públicos.
2. Subí todo el contenido de esta carpeta respetando las subcarpetas (Add file > Upload files, arrastrando los archivos y carpetas).
3. En Settings > Pages, elegí "Deploy from a branch", rama `main`, carpeta `/ (root)`, y guardá.
4. En unos minutos la página queda en `https://TU-USUARIO.github.io/oasis-spa/`.
5. Con la dirección definitiva, en `index.html` descomentá la línea `og:image` y poné la URL completa de `assets/img/og.jpg`. Es la imagen que muestra WhatsApp al compartir el link.

Se puede usar un dominio propio desde Settings > Pages > Custom domain.

## Regenerar los estilos (solo si agregás clases nuevas de Tailwind)

Con Node instalado, desde esta carpeta:

```
npx @tailwindcss/cli@4 -i tailwind/entrada.css -o assets/css/oasis.css --minify
```

## Pendientes

- Contraindicaciones: sauna e hidromasaje son definitivas. Masoterapia, termomasaje Nuga y ventosas siguen siendo borradores (buscá `contraindicaciones:` en index.html para cambiarlas).
- Enlace de la ficha de Google Maps (hoy "Cómo llegar" usa una búsqueda por dirección).
- Tarifa de pareja de Renacer Real (hoy dice "A consultar").
- Foto propia de la camilla Nuga y del facial (las actuales no son del spa).
- Servicios y circuitos se arman con JavaScript: para mejor SEO, generarlos en HTML estático.
