# Psicorel — Sitio web

Sitio web estático de **Psicorel — Leticia Cabeza Delgado**, psicóloga y psicoterapeuta en Chamberí (28010 Madrid). Reconstrucción moderna, accesible y bilingüe (ES/FR) basada en el contenido de [psicologo-madridcentro.com](https://psicologo-madridcentro.com/).

## Stack

HTML5 + CSS3 + JavaScript vanilla. Sin framework ni build step: se sirve tal cual.

- Tipografía **Geist** (Google Fonts).
- Sistema de color en `oklch` con variables CSS (`assets/styles.css`).
- Datos estructurados **JSON-LD**: `schema.org/Psychologist` (homes y contacto), `BreadcrumbList` (subpáginas) y `Person` (trayectoria).
- Sitio **completamente bilingüe**: cada página ES tiene su hermana FR, con `hreflang` recíproco.
- Imágenes `<img>` nativas con `alt`, `width`/`height` y carga diferida.

## Estructura

```
.
├── index.html                # Inicio (ES)          ├── index-fr.html             # Accueil (FR)
├── terapia-individual.html   # Individual (ES)      ├── therapie-individuelle.html # Individuelle (FR)
├── espacio-grupal.html       # Grupo (ES)           ├── espace-groupal.html       # Groupe (FR)
├── para-profesionales.html   # Terapeutas (ES)      ├── pour-professionnels.html  # Professionnels (FR)
├── trayectoria.html          # Trayectoria (ES)     ├── parcours.html             # Parcours (FR)
├── actividades.html          # Actividades (ES)     ├── activites.html            # Activités (FR)
├── colaboraciones.html       # Colaboraciones (ES)  ├── collaborations.html       # Collaborations (FR)
├── contacto.html             # Contacto (ES)        ├── contact-fr.html           # Contact (FR)
├── 404.html                  # Página de error (rutas root-absolutas)
├── assets/styles.css         # Hoja de estilos única
├── assets/img/               # Fotografías
├── research/                 # Contenido original extraído (referencia)
└── screenshots/              # Capturas de referencia
```

> `image-slot.js` y `.image-slots.state.json` son restos del prototipo (web component de placeholders) y **ya no los usa ninguna página**.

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

## Despliegue

El repo incluye un workflow de **GitHub Pages** (`.github/workflows/deploy.yml`) que publica la raíz en cada push a `main`. Para activarlo: *Settings → Pages → Source: GitHub Actions*.

También sirve para Netlify, Vercel o cualquier hosting estático (directorio raíz, sin build).

## Formulario de contacto

Los formularios de `contacto.html` y `contact-fr.html` envían por `POST` a **Formspree**. El endpoint lleva un **placeholder**:

```html
<form action="https://formspree.io/f/FORMSPREE_ID" method="POST">
```

Para activarlo: crear una cuenta en [formspree.io](https://formspree.io/), añadir un formulario nuevo con el correo de destino y sustituir `FORMSPREE_ID` por el ID que devuelve **en las dos páginas**. Hasta entonces el envío falla.

## Imágenes

Las imágenes están alojadas **localmente en `assets/img/`** (descargadas del sitio original) y se cargan con `<img>` nativas: `alt` descriptivo, `width`/`height` reales para evitar saltos de layout, `loading="lazy"` salvo el hero. Para usar fotos propias, reemplaza el archivo (recomendado: optimizadas en WebP/AVIF) y actualiza `width`/`height` y `alt`.

## Publicación / dominio

Configurado para `https://jesusprodriguezunir.github.io/Psicorel/` (repo de proyecto `jesusprodriguezUnir/Psicorel`, servido bajo el subpath `/Psicorel/`). Las etiquetas `canonical`, `og:url`, `hreflang`, el JSON-LD y `sitemap.xml`/`robots.txt` apuntan a esa URL. Si cambias de dominio, actualízalos en las 16 páginas más `sitemap.xml` y `robots.txt`.

## Pendiente / mejoras sugeridas

- **Sustituir `FORMSPREE_ID`** por el ID real (ver arriba).
- Facilitar el **horario de atención** y las **URLs de perfiles** (redes, directorios) para completar `openingHoursSpecification` y `sameAs` en el JSON-LD.
- Optimizar las fotos (algunas superan 1 MB; `flor-en-mano.jpg` es la imagen más pesada y la principal de las dos portadas).
- Revisar textos legales (aviso legal, privacidad, cookies) si se publica.

## Contenido

El contenido textual y las imágenes pertenecen a Leticia Cabeza Delgado / Psicorel. Repositorio privado, todos los derechos reservados. No reutilizar sin autorización.
