# RutaViva — Biodiversidad de Colombia

Catálogo web interactivo para explorar especies de fauna y flora en Colombia, desarrollado con **Astro** para la asignatura *Programación IV — Frontend y Experiencia de Usuario* (UNIAJC).

## Enlaces del proyecto

- **Sitio publicado:** https://frontend-programacion-iv-uniajc.github.io/frontend-programacion-iv-crear-repo-group-2/
- **Prototipo en Figma:** https://www.figma.com/design/oqWeBZnHQRzaARZrkcOtMr/ruta-viva?node-id=32-5&t=cXZy7WvfzwHuV2St-1

## Funcionalidades

- **Catálogo con datos reales:** consumo de la [API pública de iNaturalist v1](https://api.inaturalist.org/v1/docs/) filtrado para Colombia, con respaldo local automático (`src/data/datos-de-prueba.js`).
- **Buscador y filtros en vivo:** búsqueda sin distinción de tildes ni mayúsculas, filtros por reino y familia, conteo accesible y paginación de 6 especies por página.
- **Ficha por especie:** ruta dinámica (`/catalogo/[id]`) con clasificación taxonómica, fotografía y enlace a Wikipedia.
- **Favoritos persistentes:** guardado en el navegador con `localStorage` y sincronización entre páginas.
- **Formulario de contacto validado:** validación por campo con mensajes de error accesibles y confirmación de envío.
- **Accesibilidad y rendimiento:** diseño móvil primero, sistema de variables CSS, navegación sin menú oculto, foco visible y generación estática con Astro.

## Cómo ejecutarlo localmente

1. Instalar dependencias: `npm install`
2. Iniciar servidor local: `npm run dev`
3. Compilar sitio estático: `npm run build`
4. Previsualizar compilación: `npm run preview`
5. Publicar en GitHub Pages (`gh-pages`): `npm run deploy`

## Equipo (Grupo 2)

- **David Quiñones**
- **Miguel Reinel**