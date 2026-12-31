# Portal Informativo — Ciclo Vacacional 2027-0 y Tarifario UAC (para tótem)

Réplica en página estática (GitHub Pages) de la aplicación informativa de
Apps Script:

- https://script.google.com/a/macros/uandina.edu.pe/s/AKfycbxSdGfXioXnTOWa-EbgFlojrusOTO3BYeTgZPt3XEVlw8q8uc0btMmeueVWwkOLPhCn/exec

Es un repo **aparte** del de Servicios Académicos. La página es informativa,
sin ingreso: no pide cuenta institucional y no guarda contraseñas.

Incluye, igual que la original:

- Información del Ciclo Vacacional 2027-0
- Video tutorial de la Calculadora de Cuotas en el ERP University
- Tarifario: matrícula y valor por crédito según sede y escuela (Escala 3)
- Calendarios de pago (vacacional y regular)
- Preguntas frecuentes y asistente virtual

## Publicación (GitHub Pages)

1. Repositorio público en GitHub con estos archivos en la raíz:
   `index.html`, `.nojekyll` y la carpeta `assets/`.
2. **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**.
3. Dirección pública: `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`
4. En el tótem (Android 21.5") se abre esa dirección en pantalla completa,
   **sin iniciar ninguna cuenta institucional**.

## Actualizar datos

Los datos (tarifario, calendarios, preguntas) están dentro de `index.html`,
en el objeto `window.VRAC_DATA`. Se edita ahí, se sube el cambio al repo y
GitHub Pages se actualiza en 1-2 minutos.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la página (diseño, datos VRAC_DATA, asistente). |
| `assets/fonts.css` | Fuentes Inter / Plus Jakarta Sans (Google Fonts). |
| `assets/all.min.css` | Iconos Font Awesome. |
| `assets/logo-uandina-icono.svg` | Cóndor UAC blanco (encabezado, pie, asistente e icono de pestaña). |
| `assets/banner-uac.webp` | Banner institucional. |
| `assets/uac-frontis.jpg` | Foto principal del campus. |
