# Auditoría de lanzamiento: Manual Web

Fecha: 17/12/2026. Se revisaron 108 páginas generadas.

**Herramientas:** `jekyll build`, html-proofer y un rastreo con Playwright (Chromium) a 375, 768 y 1440 px. El rastreo recogió errores de consola, recursos con 404 y desbordamiento horizontal.

## Resumen
- ✅ El sitio compila sin errores con Jekyll 4.
- ✅ El JavaScript funciona en todas las páginas probadas (menú, buscador typeahead y colapsables), con jQuery cargado.
- ✅ El diseño es correcto en escritorio y tablet. En móvil hay 3 páginas con desbordamiento.
- ✅ Existen `sitemap.xml`, `robots.txt` y `feed.xml`.

## 🔴 Críticos: arreglar antes del sábado

| # | Bug | Dónde | Arreglo |
|---|-----|-------|---------|
| 1 | **La URL del sitio está en `http://`.** El canonical, `og:url`, el sitemap y el feed apuntan a http. Esto genera contenido mixto y SEO duplicado. | `_config.yml` → `url:` | `url: https://www.manualweb.net` |
| 2 | **Enlaces rotos (404)** | `_html5/canvas.md:693` y `_html5/canvas-texto.md:94` → `{{site.baseurl}}t/html5/` | `{{site.baseurl}}/html5/` |
| 3 | Enlace rotos por errata `formualrios` | `_html5/formularios-output.md:88` | `/html5/formularios-datalist/` |
| 4 | Enlace a una página que no existe | `_svg/poligonos.md:49` → `/svg/polilineas-svg/` | Crear la página o quitar el enlace |
| 5 | La entrada del menú apunta a una página que no existe | `_data/javaee.yml:3` → `introduccion-javaee` | Quitarla o crear `_javaee/introduccion-javaee.md` |
| 6 | Falta la imagen `/img/marker.png` (404 en 4 tutoriales de formularios) | `_html/formularios-html.md`, `_html5/formularios-*.md` | Subir `img/marker.png` |

## 🟠 Altos

| # | Bug | Dónde | Arreglo |
|---|-----|-------|---------|
| 7 | **Más de 40 enlaces internos absolutos a `http://www.manualweb.net/...`.** Sacan al usuario a http y no funcionan en local ni en preview. | `_html5/*.md`, `_posts/*.md` y otros | Sustituir por `{{site.baseurl}}/...` |
| 8 | **Canonical duplicado.** `{% seo %}` ya lo genera y además hay otro manual. | `_includes/head.html` | Borrar la línea `<link rel="canonical" ...>` |
| 9 | Hay **espacio al final** dentro de `src` en los 3 scripts (`main.js "`) | `_includes/js_files.html` | Quitar el espacio antes de `"` |
| 10 | **jQuery 1.10.2 (2013)** tiene vulnerabilidades conocidas. Si falla el CDN, se rompe todo el JS del sitio. | `_includes/js_files.html` | Usar `https://code.jquery.com/jquery-1.12.4.min.js` (compatible con Bootstrap 3) |
| 11 | La hoja CSS de Mailchimp se carga por `http://`, así que el navegador la bloquea en HTTPS | `lista-de-correo.md` | Cambiar a `https://` |
| 12 | Desbordamiento horizontal en móvil | `/flask/request-flask/`, `/html/colores-html/` y `/html/estructura-envio-formularios-html/` | CSS: `samp, code { word-break: break-all; }` y tablas dentro de `.table-responsive` |

## 🟡 Medios y bajos
- **`random.html`** es pública y en cada visita hace un POST a IFTTT con `key` tomada de la URL (`null` si no se pasa). Además usa `http://`. Conviene excluirla del sitemap (`sitemap: false`) o protegerla.
- **El buscador (`search.json`) solo indexa Java, HTML, HTML5, MongoDB, SVG, Flask y el blog.** Faltan JavaScript, TypeScript, EmberJS y Java EE.
- **293 `<img>` sin atributo `alt`**, lo que afecta a la accesibilidad y al SEO de imágenes.
- **13 páginas sin `meta description` propia.**
- **No hay `og:image`**, así que al compartir en redes sociales no sale imagen.
- **Varios ajustes en `_config.yml`:** `gems:` está obsoleto (usar `plugins:`), y los enlaces sociales usan `http://`.
- **Sass da 277 avisos de deprecación** (`/` como división en Bootstrap 3). No rompe nada hoy.
- **`/allposts`** da 404 en un servidor estático genérico. Funciona en GitHub Pages, pero es más robusto usar `permalink: /allposts/`.

## No verificable desde la auditoría
Los vídeos de YouTube, AdSense, los botones de GitHub y el CDN de jQuery estaban bloqueados por la red del entorno de pruebas. Conviene revisarlos en producción el sábado.
