# Práctica 24 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

## Preguntas

 1. ¿Cuáles son los tres requisitos de una PWA y qué hace cada uno?

- Manifiesto (manifest.webmanifest): un archivo con el nombre de la app, sus íconos y sus colores. Con eso el navegador sabe cómo se llama y cómo se ve cuando se instala.
- Service worker (sw.js): un script que vive aparte de la página y se mete en medio de cada petición. Guarda archivos en caché, y por eso la app puede abrir sin internet.
- HTTPS: una conexión segura. Sin ella el navegador no   deja registrar el service worker, porque tiene mucho poder sobre las peticiones.

Si falta uno de los tres, el navegador no ofrece instalar la app.

 2. ¿Qué archivos generó `vite-plugin-pwa` en `dist/` y para qué sirve cada uno?

- manifest.webmanifest: lo que escribimos en vite.config.ts, convertido a JSON.
- sw.js: el service worker. Lo escribió Workbox con nuestra configuración de caché.
- workbox-xxxx.js: la librería Workbox, que usa sw.js por dentro.
- registerSW.js: el que le pide al navegador instalar el service worker.
- index.html: ahora trae el enlace al manifiesto y el script de registerSW.js.

 3. ¿Por qué las clases usan `NetworkFirst` y las imágenes `CacheFirst`?

Las clases cambian seguido, por ejemplo los lugares disponibles. Por eso primero se le pregunta a la red, para tener lo más reciente, y solo si falla se usa lo guardado. Las imágenes casi nunca cambian, así que conviene sacarlas primero de la caché: carga más rápido y se gastan menos datos.

 4. ¿Por qué en `npm run dev` no hay service worker?

Porque estorbaría mientras programo: guardaría versiones viejas en caché y no veria los cambios que hago. El service worker solo se genera al compilar, por eso la PWA se prueba con npm run build y npm run preview.

 5. ¿Qué diferencia hay entre una PWA y una aplicación híbrida?

Una PWA es una página web con manifiesto y service worker que se instala desde el navegador: no pasa por tiendas de apps y usa solo lo que el navegador permite (compartir, vibrar...). Una app híbrida es una app real, empaquetada con tecnología web adentro por ejemplo con Capacitor o Ionic, que se instala desde la tienda y puede usar más funciones del teléfono, como contactos o cámara, con más control.

