# ricardorivas.dev

Portfolio personal de Ricardo Rivas — desarrollador Backend & Full-Stack especializado en sistemas fintech. Sitio one-page bilingüe (ES/EN) con tema oscuro/claro.

## Stack

- **[Astro 6](https://astro.build/)** — SSG estático, output puro HTML/CSS/JS, sin framework de UI
- **TypeScript** strict
- **Vanilla JS** para toda la interactividad del cliente (sin React, sin Vue)
- **`@astrojs/sitemap`** para generación automática del sitemap

## Correr localmente

```sh
npm install
npm run dev       # http://localhost:4321
npm run build     # genera ./dist/
npm run preview   # preview del build de producción
```

## Actualizar contenido

Todo el copy (textos, proyectos, experiencia, etc.) vive en un solo archivo:

**[`src/data/i18n.ts`](src/data/i18n.ts)** — objeto `as const` con todo el contenido en ES y EN.

Imágenes reemplazables sin tocar código:
- `public/assets/cv-ricardo-rivas.pdf` — CV descargable
- `src/assets/profile/ricardo.jpg` — foto de perfil (reconstruir tras reemplazar)
- `src/assets/projects/*.png` — screenshots de proyectos (el build las convierte a WebP)

## Arquitectura

### i18n (bilingüe)

El HTML emite **ambos idiomas simultáneamente**. El CSS los muestra/oculta según el atributo `data-lang` en `<html>`:

```css
[data-lang="es"] [lang="en"] { display: none !important; }
[data-lang="en"] [lang="es"] { display: none !important; }
```

El script en `BaseLayout.astro` lee `localStorage` o `navigator.language` al cargar; el botón del navbar lo cambia en cliente.

### Componentes

Cada sección es un componente Astro en `src/components/`:

```
Navbar → Hero → About → Skills → Experience → Projects → Lab → Education → Contact → Footer
```

Componentes de soporte: `ImageSlider`, `ServiceCard`, `BrowserFrame`.

### Interactividad cliente

Todo en un único bloque `<script>` en `BaseLayout.astro`:
- Toggle de tema (`data-theme` en `<html>` + `localStorage`)
- Toggle de idioma (`data-lang` + `localStorage`)
- Scroll reveal (`IntersectionObserver` sobre `.reveal`)
- Shadow del navbar al hacer scroll
- Image slider (event delegation sobre `[data-slider-prev/next/dot]`)

### Estilos

`src/styles/global.css` (~1700 líneas) es el sistema de diseño completo. Sin estilos scoped en componentes. Variables CSS para todos los design tokens y temas dark/light.

## Secciones

| # | ID | Descripción |
|---|---|---|
| 01 | `#about` | Foto + bio + facts |
| 02 | `#skills` | Stack técnico en formato terminal |
| 03 | `#experience` | Timeline de experiencia |
| 04 | `#projects` | Bento grid de proyectos con image slider |
| 05 | `#lab` | Homelab: diagrama SVG de red + servicios activos |
| 06 | `#education` | Universidad + certificaciones |
| 07 | `#contact` | Links directos + formulario (en desarrollo) |
