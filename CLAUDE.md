# Web de AVALNET (www.avalnet.org): normas para trabajar en este repositorio

Este repositorio es la web pública de AVALNET (Asociación de Empresas y Profesionales Digitales de la Comunitat Valenciana). GitHub Pages publica automáticamente en www.avalnet.org todo lo que llega a la rama `main`, en uno o dos minutos.

Trabajan en él la presidencia de AVALNET y el gerente, cada uno con su cuenta de GitHub y, a veces, a la vez.

## 1. Cómo está hecha la web

- **Es estática.** No hay WordPress, base de datos ni proceso de compilación: se editan directamente los ficheros HTML y se publica con commit y push.
- **Procede de una copia del antiguo WordPress** (tema Karma, Elementor, plugins Aheto y wp-blog-manager). Las clases CSS, los `data-id` de Elementor y la estructura HTML deben conservarse tal cual; cambiarlas descoloca el diseño.
- **La cabecera (menú) y el pie de página están copiados en cada HTML**, no en un fichero común. Un cambio en el menú o en el pie hay que aplicarlo en TODOS los `index.html` donde aparezca (unas 60 páginas). Búscalos con grep y comprueba que no queda ninguno sin cambiar.
- **Páginas de noticias (`blog/<slug>/`) y listado del blog:** al final llevan el bloque «Suscríbete a nuestro boletín», la franja «Miembros de» y el pie completo, igual que la página de Noticias, más un pequeño `<style>` en el `<head>` que los estira a todo el ancho. Al crear una noticia copiando la plantilla se conservan; no los quites.
- Las imágenes están en `wp-content/uploads/AAAA/MM/`. Las nuevas se guardan en la carpeta del año y mes en curso.
- Las rutas internas empiezan siempre por `/` (por ejemplo `/contacto/`), nunca por `https://www.avalnet.org/` ni por rutas relativas.

### Mapa de páginas

| Ruta | Contenido |
|---|---|
| `index.html` | Portada: presentación, carrusel de noticias, franjas de logos («Miembros de»). |
| `la-asociacion/` | Quiénes somos, Órganos de gobierno, bloque TRANSPARENCIA (REGIA, Ley 25/2018). |
| `servicios/` | Qué hacemos. |
| `noticias/` | Listado de noticias (plugin wp-blog-manager). |
| `category/blog/` | Listado del blog (tarjetas). |
| `blog/<slug>/` | Una página por noticia o jornada. |
| `convenios-de-colaboracion/` | Partners y patrocinadores (logos con enlace). |
| `punto-pidi/` | Punto PIDI – CDTI, con formulario propio. |
| `contacto/` y `contacto-interesado-socio/` | Formularios de contacto. |
| `gracias/` | Página a la que llevan los formularios tras enviarse. |
| `aviso-legal/` y `politica-de-cookies/` | Textos legales. |
| `404.html` | Redirige a la portada. |

## 2. Lo que NO se toca sin permiso expreso de presidencia

- **Ficheros de infraestructura:** `CNAME`, `.nojekyll`, `robots.txt` y este `CLAUDE.md`. Borrar o cambiar el `CNAME` deja la web fuera del dominio avalnet.org.
- **Formularios.** Envían a Web3Forms (`action="https://api.web3forms.com/submit"`) con una `access_key` pública que no se debe cambiar ni borrar. Tampoco se tocan los campos ocultos `subject`, `from_name`, `redirect` y `botcheck`, ni la casilla obligatoria de privacidad y su texto legal. Los nombres de campo deben ser sin tildes ni símbolos (`Telefono`, no `Teléfono`): el cortafuegos de Web3Forms rechaza los otros.
- **Textos legales:** aviso legal, política de cookies, cláusulas de protección de datos de los formularios y el bloque TRANSPARENCIA.
- **Patrocinadores y partners:** añadir o quitar logos de empresas.
- **Órganos de gobierno**, cargos y nombres de la junta directiva.
- **Borrar páginas** o cambiar sus rutas (romperían enlaces externos).
- **El script del año del pie** (`<span class="avl-year">` y el pequeño script al final de cada página), que actualiza el año del copyright automáticamente.

Si la tarea afecta a algo de esta lista, avisa al usuario y pídele que confirme que tiene el visto bueno de presidencia antes de publicar.

## 3. Forma de trabajar en cualquier cambio

1. **Copia de trabajo:** trabaja siempre sobre una copia descargada de GitHub (`git clone` o la que te dé Claude Code). Nunca sobre carpetas sincronizadas con OneDrive.
2. **Actualiza antes de empezar** con `git pull`: otra persona puede haber publicado.
3. **Haz el cambio mínimo** que pide la tarea. No reformatees ficheros, no reordenes atributos ni «limpies» código ajeno a la tarea: los diffs deben ser pequeños y revisables.
4. **Texto:** español de España, tono institucional y sobrio, sin superlativos ni lenguaje de marketing. Respeta el texto que te den; corrige solo erratas evidentes y di cuáles.
5. **Imágenes nuevas:**
   - JPG o PNG, en `wp-content/uploads/AAAA/MM/`, con nombre en minúsculas, sin tildes ni espacios y separado por guiones.
   - Fotos y carteles: unos 1536 px de ancho como máximo y menos de 400 KB si es posible.
   - Logos: PNG con fondo transparente. Ajústalo para que se vea del mismo tamaño que los logos vecinos, añadiendo margen transparente si hace falta, en vez de forzar anchos en el HTML.
   - Pon siempre un `alt` descriptivo.
6. **Enlaces externos** con `target="_blank" rel="noopener"`.
7. **Comprobación antes de publicar:**
   - Que todas las imágenes y enlaces internos que hayas añadido existen en el repositorio.
   - Que las etiquetas `div` abiertas y cerradas cuadran en el bloque modificado.
   - Si puedes, levanta un servidor local (`python3 -m http.server 8000` en la raíz) y revisa la página en escritorio y móvil.
8. **Resumen antes de publicar.** Enseña al usuario qué ficheros cambian y qué se verá distinto en la web, y **espera su confirmación**.
9. **Publicación:**
   - Commit en `main` con un mensaje claro en español (por ejemplo «Partners: añadido logo de X») y `git push`.
   - Si el push es rechazado porque hay cambios nuevos: `git pull --rebase`, revisa y vuelve a hacer push.
   - **Nunca** uses `push --force` ni reescribas el historial.
10. **Verificación:** recuerda al usuario que en 1 o 2 minutos compruebe el cambio en www.avalnet.org, recargando con Ctrl+F5.
11. **Deshacer:** si algo sale mal, `git revert` del commit afectado y push. No borres commits.

Si el sitemap queda afectado (página nueva o eliminada), actualiza `sitemap.xml`.

## 4. Receta: publicar una noticia o jornada

Plantilla de referencia: `blog/ecosistema-de-financiacion-empresarial-oportunidades-2027-18-diciembre-2026/index.html`. Copia esa carpeta y sustituye solo el contenido.

1. **Imágenes:**
   - el cartel en `wp-content/uploads/AAAA/MM/<nombre>.jpg` (unos 1536 px de ancho);
   - una miniatura `<nombre>-600x400.jpg` (600 px de ancho como máximo).
2. **Página `blog/<slug>/index.html`.** El slug va en minúsculas, sin tildes, con guiones y con la fecha del evento al final (por ejemplo `...-18-diciembre-2026`). Sustituye:
   - `<title>`: «<Título> – AVALNET».
   - `<meta name="description">`: una frase de resumen.
   - `<h1 class="karma-blog--single__title">`: «<Título del evento> &#8211; <Día de la semana> <día> de <mes> <año>».
   - `karma-blog--single__date`: fecha de PUBLICACIÓN con el formato «diciembre 1, 2026».
   - Clase `postid-NNNNN` del `<body>`: un número nuevo, el más alto existente más 1.
   - Todas las apariciones del slug antiguo, incluido el canonical.
   - Imagen de `karma-blog--single__banner`: el cartel grande.
   - Contenido de `karma-blog--single__content-wrapper`, en este orden:
     - párrafos del texto;
     - bloque de Fecha, Horario y Lugar, copiado de la plantilla con sus iconos (`/wp-content/uploads/2025/12/32.png`, `…/32-afb974b7-1e73-4b4d-a13f-a51633e4e3d4.png`, `…/32-2db0978c-dcbd-42b8-907e-7380f96fc199.png`);
     - bloques del programa como «<strong>✔ Bloque:</strong> …»;
     - botón «INSCRÍBETE AQUÍ» copiado de la plantilla, con el enlace de inscripción.
   - **Formato obligatorio (espaciado y bloque del evento):** copia de la plantilla el `<style id="avl-news-css">` del `<head>` y mantén la estructura `<div class="avl-news"> … </div>` alrededor de todo el contenido. Fecha, horario y lugar van siempre juntos dentro de `<div class="avl-evento"> … </div>`, que los muestra separados del texto con más aire, iconos y letra algo mayor, sin fondo ni marco (se ve el fondo de la página). No pongas márgenes a mano: el estilo ya deja aire entre párrafos, títulos, imágenes y botones. Si añades un apartado con título (por ejemplo «Agenda y ponentes»), usa `<h3>`. Orden recomendado: cartel arriba → texto → bloque del evento → bloques del programa → imágenes adicionales (agenda, ponentes) → botón «INSCRÍBETE AQUÍ» al final.
3. **Listados.** Añade la noticia arriba del todo en los tres, copiando un bloque existente:
   - `index.html`: un `swiper-slide` del carrusel `aheto-cpt--slider`, con la fecha de publicación, el título y un extracto que termine en «&#8211; Fecha: … &#8211; Horario: … &#8211; Lugar: …».
   - `noticias/index.html`: un bloque `wpbm-list-inner-wrap` con:
     - la miniatura (`width="600" height="400"`);
     - la fecha «1 diciembre  2026», con dos espacios entre el mes y el año;
     - el título, el resumen y «Leer más»;
     - los enlaces de compartir con el título y el slug nuevos.
   - `category/blog/index.html`: un bloque `karma-blog--post`, con la miniatura, la fecha «diciembre 1, 2026», el título y el texto con «&#8211; Fecha/Horario/Lugar» separados por `<br />`.
4. **ORDEN en los listados: siempre de lo más reciente a lo más antiguo.** Si se publican varias jornadas a la vez, la de fecha de celebración más tardía va primero. Cuando presidencia pida «orden cronológico», significa este orden inverso.
5. **`sitemap.xml`:** añade `<url><loc>https://www.avalnet.org/blog/<slug>/</loc></url>` antes de `</urlset>`.
6. **Comprueba los datos.** Fechas coherentes entre texto y cartel; si hay varios enlaces de inscripción, que lleven al mismo formulario; cargos de autoridades actualizados. Ante cualquier duda, pregunta antes de publicar.

## 5. Recetas rápidas para otros cambios

- **Cambiar un texto de una página:** edita solo el texto dentro de su etiqueta, sin tocar las etiquetas ni las clases que lo rodean.
- **Cambiar una imagen o un logo:** sube la nueva imagen y cambia el `src` (y el `srcset`, si existe, o elimínalo). Conserva `width` y `height` si la proporción es la misma.
- **Cambiar el enlace de un logo:** cambia el `href` del `<a>` que lo envuelve.
- **Cambiar el menú o el pie:** aplícalo en todos los `index.html` y en `404.html`, si procede, y confirma con grep que no queda ninguno sin cambiar.
- **Página nueva:** copia la página existente más parecida, cambia el contenido, el `<title>` y el canonical, añádela al menú en todas las páginas si debe aparecer en él, y al `sitemap.xml`. (Requiere el visto bueno de presidencia.)
- **Quitar una noticia:** quítala de los tres listados. Su página se puede dejar, para no romper enlaces, o eliminar con el visto bueno de presidencia.

## 6. Copias de seguridad

Presidencia guarda copias en OneDrive (AVALNET › Copia web avalnet.org (GitHub)). Además, el propio historial de GitHub permite volver a cualquier versión anterior con `git revert`.
