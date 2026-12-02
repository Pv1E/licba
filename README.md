# LicYA

Página de la app "LicYA: Todo sobre tu licencia" (CABA), publicada con GitHub Pages.

- `datos.json`: precios, plazos y enlaces que la app baja de internet para actualizarse sin sacar una versión nueva. Cada dato lleva su fuente y la fecha en que se consultó.
- `privacidad.html`: política de privacidad de la app.
- `index.html`: página de inicio.

App independiente. No pertenece al Gobierno de la Ciudad de Buenos Aires ni a ningún organismo público.

## Cómo se cambia un precio
1. En `datos.json`, cambiar el `valor` y el `consultado` del dato.
2. Subir en 1 el número `version` y poner la fecha en `actualizado`.
3. Guardar el cambio en este repositorio: la app lo toma la próxima vez que se abre con internet.
