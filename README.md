# Psicorel — Sitio web

Sitio web estático de **Psicorel — Leticia Cabeza Delgado**, psicóloga y psicoterapeuta en Chamberí (28010 Madrid). Reconstrucción moderna, accesible y bilingüe (ES/FR) basada en el contenido de [psicologo-madridcentro.com](https://psicologo-madridcentro.com/).

## Stack

HTML5 + CSS3 + JavaScript vanilla. Sin framework ni build step: se sirve tal cual.

- Tipografía **Geist** (Google Fonts).
- Sistema de color en `oklch` con variables CSS (`assets/styles.css`).
- Datos estructurados **JSON-LD** (`schema.org/Psychologist`) para SEO.
- `hreflang` ES/FR y página francesa independiente.
- Componente `<image-slot>` (`image-slot.js`): placeholders de imagen rellenables; en un servidor estático normal cargan la imagen del atributo `src` como *fallback*.

## Estructura

```
.
├── index.html                # Inicio (ES)
├── index-fr.html             # Inicio (FR)
├── terapia-individual.html   # Exploración individual
├── espacio-grupal.html       # Exploración en grupo
├── para-profesionales.html   # Supervisión / terapeutas
├── trayectoria.html          # Trayectoria profesional
├── actividades.html          # Actividades
├── colaboraciones.html       # Colaboraciones
├── contacto.html             # Dónde encontrarme
├── assets/styles.css         # Hoja de estilos única
├── image-slot.js             # Web component de imágenes
├── research/                 # Contenido original extraído (referencia)
└── screenshots/              # Capturas de referencia
```

## Desarrollo en local

Requiere [Node.js](https://nodejs.org/) (para el servidor de desarrollo).

```bash
npm install
npm run dev
```

Abre <http://localhost:3000>.

Alternativas sin Node:

```bash
# Python 3
python -m http.server 3000

# PHP
php -S localhost:3000
```

> No abras los `.html` con `file://`: `image-slot.js` usa `fetch()` y necesita servirse por HTTP.

## Despliegue

El repo incluye un workflow de **GitHub Pages** (`.github/workflows/deploy.yml`) que publica la raíz en cada push a `main`. Para activarlo: *Settings → Pages → Source: GitHub Actions*.

También sirve para Netlify, Vercel o cualquier hosting estático (directorio raíz, sin build).

## Imágenes

Las imágenes están alojadas **localmente en `assets/img/`** (descargadas del sitio original). Los `<image-slot>` las cargan por `src`. Para usar fotos propias, reemplaza el archivo correspondiente en `assets/img/` (recomendado: optimizadas en WebP/AVIF) o actualiza el atributo `src`.

## Publicación / dominio

Configurado para `https://jesusprodriguezunir.github.io/Psicorel/` (repo de proyecto `jesusprodriguezUnir/Psicorel`, servido bajo el subpath `/Psicorel/`). Las etiquetas `canonical`, `og:url`, `hreflang`, el JSON-LD y `sitemap.xml`/`robots.txt` apuntan a esa URL. Si cambias de dominio, actualízalos en las 9 páginas más `sitemap.xml` y `robots.txt`.

## Pendiente / mejoras sugeridas

- El formulario de contacto usa `mailto:` (abre el cliente de correo del visitante). Para recibir los envíos directamente, conectar a un servicio (Formspree o endpoint propio).
- Completar la traducción FR del resto de páginas (actualmente solo `index-fr.html`; su navegación enlaza a las páginas ES mientras tanto).
- Reemplazar las fotos por activos propios optimizados si se desea (algunas superan 1 MB).
- Revisar textos legales (aviso legal, privacidad, cookies) si se publica.

## Contenido

El contenido textual y las imágenes pertenecen a Leticia Cabeza Delgado / Psicorel. Repositorio privado, todos los derechos reservados. No reutilizar sin autorización.
