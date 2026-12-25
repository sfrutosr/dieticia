# dieticia.com

Código fuente de **[dieticia.com](https://dieticia.com)**, la web profesional y blog divulgativo de **Leticia Medialdea**, Dietista-Nutricionista colegiada.

## Estructura del proyecto

- **`/` (Portada):** Página estática en HTML5, CSS3 y Vanilla JS puro.
- **`/blog/` (Blog):** Generado con [Hugo](https://gohugo.io/) y el tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod), compilado y desplegado automáticamente mediante GitHub Actions.
- **Descubrimiento y SEO:**
  - `sitemap.xml` y `blog/sitemap.xml`
  - `blog/index.xml` (Feed RSS)
  - `llms.txt` (resumen estructurado del sitio para modelos de lenguaje)

## Filosofía y privacidad

- **0 cookies · 0 trackers · 0 publicidad:** Sin scripts de analítica de terceros ni banners invasivos.
- **Modo claro / oscuro:** La preferencia visual se guarda únicamente en el `localStorage` del navegador.
- **Rendimiento:** Alojamiento estático servido a través de GitHub Pages con HTTPS forzado (`Enforce HTTPS`).

## Dominios

- **Principal:** `https://dieticia.com/` (registros `A` apuntando a GitHub Pages y `CNAME` `www` → `sfrutosr.github.io`).
- **Secundario:** `dieticia.es` y `www.dieticia.es` redirigidos mediante redirección permanente **301** hacia `https://dieticia.com/`.

## Despliegue

Cualquier cambio subido a la rama `main` se publica automáticamente en GitHub Pages.
