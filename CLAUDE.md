# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Sitio web estático de **Psicorel — Leticia Cabeza Delgado**, psicóloga en Chamberí
(Madrid). HTML5 + CSS3 + JavaScript vanilla. **Sin framework ni build step**: los
`.html` se sirven tal cual. Bilingüe ES/FR.

## Comandos

```bash
npm install        # instala 'serve' (única devDependency)
npm run dev        # sirve la raíz en http://localhost:3000
```

No hay build, lint ni tests. Alternativas sin Node: `python -m http.server 3000`
o `php -S localhost:3000`.

**No abrir los `.html` con `file://`**: `image-slot.js` usa `fetch()` y necesita
servirse por HTTP, o las imágenes no cargan.

## Arquitectura

- **Una página = un archivo HTML completo en la raíz.** No hay plantillas ni
  includes: el `<head>`, el `<header>`/nav y el `<footer>` están **duplicados en
  cada `.html`**. Un cambio de navegación, marca o pie de página debe replicarse a
  mano en todas las páginas (`index.html`, `terapia-individual.html`,
  `espacio-grupal.html`, `para-profesionales.html`, `trayectoria.html`,
  `actividades.html`, `colaboraciones.html`, `contacto.html`, `index-fr.html`).

- **CSS único:** `assets/styles.css` para todo el sitio. Es el "AMPA Design System":
  paleta teal + ámbar definida con variables CSS en `oklch` bajo `:root` (`--deep`,
  `--accent`, `--gold`, `--paper`, `--ink`…), tipografía Geist. Usa esas variables y
  las clases existentes (`.wrap`, `.btn`/`.btn-primary`/`.btn-ghost`, `.eyebrow`,
  `.lede`, `.chip`, `.hero`…) en vez de colores/medidas crudos.

- **SEO:** cada página lleva `<title>`, `<meta description>`, `canonical` y
  `hreflang` es/fr. `index.html` incluye además JSON-LD `schema.org/Psychologist`
  con NAP (dirección, teléfono, colegiada nº). Mantener esos datos coherentes entre
  páginas y con el footer.

- **`image-slot.js` — web component `<image-slot>`:** placeholder de imagen
  rellenable. Lee/escribe un sidecar `.image-slots.state.json` en la raíz vía
  `window.omelette.writeFile` (runtime de artifacts de Claude). **Fuera de ese
  runtime el slot es de solo lectura** y muestra como fallback la imagen de su
  atributo `src`. Esos `src` ya apuntan a imágenes **locales en `assets/img/`**
  (descargadas del sitio original); para reemplazarlas por fotos nuevas, sustituye
  el archivo en `assets/img/` o cambia el `src`. El atributo `id` es obligatorio
  para que el drop persista. El archivo lleva `@ds-adherence-ignore` (usa px/hex
  crudos a propósito): no aplicar el design system aquí.

- **SEO/dominio:** el sitio se publica en `https://jesusprodriguezunir.github.io/Psicorel/`
  (repo de proyecto `jesusprodriguezUnir/Psicorel`, servido bajo el subpath `/Psicorel/`).
  Los enlaces internos son **relativos** (`index.html`, `assets/…`) y funcionan bajo el
  subpath; no uses rutas root-absolutas (`/algo`). Los `canonical`,
  `og:url`, `hreflang`, el `url` del JSON-LD y `sitemap.xml` usan ese dominio. Si
  cambia el dominio, hay que actualizarlos en las 9 páginas + `sitemap.xml` +
  `robots.txt`. Las subpáginas no tienen versión FR: solo `index.html`↔`index-fr.html`
  declaran `hreflang` recíproco.

## Bilingüe

Solo `index.html` (ES) tiene su par `index-fr.html` (FR). El resto de páginas aún
no están traducidas. Al traducir, replicar la estructura y actualizar `lang`,
`hreflang`, el selector ES/FR del header y los enlaces de nav.

## Despliegue

`.github/workflows/deploy.yml` publica la raíz en **GitHub Pages** en cada push a
`main` (sin build, sube `.` como artefacto). También sirve cualquier hosting
estático (Netlify, Vercel) apuntando a la raíz.

## Pendientes conocidos

- El formulario de contacto usa `mailto:` (abre el cliente de correo). Para recibir
  los envíos sin depender del correo del visitante, conectar a Formspree/endpoint.
- Completar la traducción FR del resto de páginas (solo `index-fr.html` está hecha;
  su nav enlaza a las páginas ES mientras tanto).
- Reemplazar las fotos de `assets/img/` por activos propios optimizados si se desea
  (varias superan 1 MB: `flor-en-mano.jpg`, `colaboraciones.jpg`).
- Revisar textos legales (aviso legal, privacidad, cookies) antes de publicar.

## Referencia

`research/contenido-original.md` y `screenshots/` contienen el contenido e imágenes
de referencia extraídos del sitio original.
