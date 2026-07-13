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

## Arquitectura

- **Una página = un archivo HTML completo en la raíz.** No hay plantillas ni
  includes: el `<head>`, el `<header>`/nav y el `<footer>` están **duplicados en
  cada `.html`**. Un cambio de navegación, marca o pie de página debe replicarse a
  mano en las **16 páginas**: 8 en español (`index.html`, `terapia-individual.html`,
  `espacio-grupal.html`, `para-profesionales.html`, `trayectoria.html`,
  `actividades.html`, `colaboraciones.html`, `contacto.html`) y sus 8 hermanas en
  francés (`index-fr.html`, `therapie-individuelle.html`, `espace-groupal.html`,
  `pour-professionnels.html`, `parcours.html`, `activites.html`,
  `collaborations.html`, `contact-fr.html`).
  `404.html` es aparte: no lleva header ni footer y es la única página con rutas
  **root-absolutas** (`/Psicorel/assets/…`), porque GitHub Pages la sirve desde
  cualquier profundidad de URL y las rutas relativas se romperían ahí.

- **Imágenes: `<img>` nativas.** Todas llevan `alt` descriptivo, `width`/`height`
  reales (evitan CLS) y `loading="lazy" decoding="async"`; el hero de las dos homes
  usa `fetchpriority="high"` en vez de lazy. El encaje lo dan las reglas de
  `assets/styles.css` (`.arch img`, `.card-media img` → `object-fit: cover`;
  `.foot-seal img`, `.aside-seal` → `contain`), no atributos del HTML.

- **CSS único:** `assets/styles.css` para todo el sitio. Es el "AMPA Design System":
  paleta teal + ámbar definida con variables CSS en `oklch` bajo `:root` (`--deep`,
  `--accent`, `--gold`, `--paper`, `--ink`…), tipografía Geist. Usa esas variables y
  las clases existentes (`.wrap`, `.btn`/`.btn-primary`/`.btn-ghost`, `.eyebrow`,
  `.lede`, `.chip`, `.hero`…) en vez de colores/medidas crudos.

- **SEO:** cada página lleva `<title>`, `<meta description>`, `canonical`,
  `theme-color`, OG/Twitter con imagen y `hreflang` es/fr/x-default **recíproco con
  su hermana del otro idioma**. Las homes (`index.html`, `index-fr.html`) y las dos
  páginas de contacto llevan JSON-LD `schema.org/Psychologist` con NAP, `geo`,
  `priceRange` y el mismo `@id` (`…/Psicorel/#psicorel`); las 12 subpáginas llevan
  `BreadcrumbList`, y `trayectoria.html`/`parcours.html` añaden un `Person` que
  referencia ese `@id` vía `worksFor`. Los datos de contacto (teléfono
  `+34 91 134 07 15`, correo `lcabdel@cop.es`) están repetidos en el JSON-LD, el
  footer de las 16 páginas, las páginas de contacto y `404.html`: al tocar uno,
  tócalos todos. **Sin `openingHoursSpecification` ni `sameAs`**: faltan el horario
  real y las URLs de perfiles; añádelos cuando los facilite la clienta, no los
  inventes.

- **Imágenes en `assets/img/`** (descargadas del sitio original). Para usar fotos
  propias, sustituye el archivo o cambia el `src` — y actualiza `width`/`height`
  y el `alt` de esa `<img>`.

- **`image-slot.js` quedó retirado.** Era un web component `<image-slot>` de
  placeholders rellenables que dependía del runtime de artifacts de Claude. Ninguna
  página lo carga ya (todas las fotos son `<img>` nativas). El archivo y el sidecar
  `.image-slots.state.json` siguen en el repo pero **no forman parte del sitio**: no
  los reintroduzcas.

- **SEO/dominio:** el sitio se publica en `https://jesusprodriguezunir.github.io/Psicorel/`
  (repo de proyecto `jesusprodriguezUnir/Psicorel`, servido bajo el subpath `/Psicorel/`).
  Los enlaces internos son **relativos** (`assets/…`, `contacto.html`…) y funcionan bajo
  el subpath; la home ES se enlaza como `./` (coincide con su canonical) y la FR como
  `index-fr.html`. No uses rutas root-absolutas (`/algo`) salvo en `404.html`. Los
  `canonical`, `og:url`, `hreflang`, el `url` del JSON-LD y `sitemap.xml` usan ese
  dominio. Si cambia el dominio, hay que actualizarlos en las 16 páginas +
  `sitemap.xml` + `robots.txt`.

- **Formulario de contacto → Formspree.** `contacto.html` y `contact-fr.html` hacen
  `POST` a `https://formspree.io/f/FORMSPREE_ID`. **`FORMSPREE_ID` es un placeholder:**
  hay que crear el formulario en formspree.io y sustituirlo **en las dos páginas**.
  Llevan honeypot (`_gotcha`) y `_subject`; la redirección tras el envío es la de
  Formspree por defecto.

## Bilingüe

Las 8 páginas ES tienen su hermana FR (ver lista arriba). Cada par se enlaza con
`hreflang` recíproco y con el selector ES/FR del header, que apunta **a la hermana
concreta**, no a la home del otro idioma. Al crear o traducir una página hay que
actualizar `lang`, `hreflang` en ambas hermanas, el selector, la nav, el
`BreadcrumbList` y `sitemap.xml`.

## Despliegue

`.github/workflows/deploy.yml` publica la raíz en **GitHub Pages** en cada push a
`main` (sin build, sube `.` como artefacto). Requiere *Settings → Pages → Source:
GitHub Actions* en el repo. El `.nojekyll` de la raíz evita que Pages procese el
sitio con Jekyll. También sirve cualquier hosting estático (Netlify, Vercel)
apuntando a la raíz.

## Pendientes conocidos

- **Sustituir `FORMSPREE_ID`** por el ID real en `contacto.html` y `contact-fr.html`
  (hasta entonces el formulario no entrega los envíos).
- Pedir a la clienta el **horario de apertura** y las **URLs de perfiles** para
  completar `openingHoursSpecification` y `sameAs` en el JSON-LD.
- Optimizar las fotos de `assets/img/` (varias superan 1 MB: `flor-en-mano.jpg`,
  `colaboraciones.jpg`); `flor-en-mano.jpg` es el LCP de las dos homes.
- Revisar textos legales (aviso legal, privacidad, cookies) antes de publicar.

## Referencia

`research/contenido-original.md` y `screenshots/` contienen el contenido e imágenes
de referencia extraídos del sitio original.
