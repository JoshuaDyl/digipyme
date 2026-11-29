# DigiPyme · sitio web

Sitio estático (HTML, CSS y JavaScript sin librerías), publicado en Netlify.

```
src/
  index.html          página principal
  css/styles.css      estilos
  js/app.js           interacciones (menú, pestañas por giro, formulario → WhatsApp)
  assets/             logo, íconos, fuentes y videos de ejemplo
  _redirects          redirige las páginas anteriores a las secciones nuevas
netlify.toml          Netlify publica la carpeta src/ sin compilar
```

## Cambios frecuentes
- **Número de WhatsApp:** en `js/app.js` (variable `WHATSAPP`) y en los enlaces `wa.me` de `index.html`.
- **Giros y textos de “Para tu negocio”:** lista `GIROS` en `js/app.js`.
- Si cambias `styles.css` o `app.js`, sube el número de versión (`?v=1` → `?v=2`) en `index.html` para que los navegadores tomen la versión nueva.

## Probar en tu compu
```
npx serve src
```
