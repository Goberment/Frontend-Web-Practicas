# Práctica 25 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

## Preguntas

1. ¿En qué se diferencia una app de React Native de una página web dentro de una app?

Una app web en un WebView es básicamente una página metida en un navegador disfrazado de app. La de React Native es una app de verdad: sus pantallas son componentes nativos del celular, así que se siente más fluida y puede usar cosas como el GPS directamente.

2. ¿Qué archivos de la app de React reusaste sin cambios y por qué se pudo?

Reutilicé casi toda la lógica: tipos.ts, servicios/gimnasio.ts y el hook useClases.ts, porque no dependen de la pantalla. Lo que cambió fue la parte visual en vez de div y CSS, ahora View, Text, FlatList y estilos de React Native y api.ts, para poner la dirección del servidor.

3. ¿Por qué en el celular no sirve `http://localhost:3000`?

Porque en el celular localhost es el propio celular, no mi computadora, y ahí no hay ningún backend. Puse la IP de mi compu en la red (192.168.12.101:3000) en el archivo .env.
 
4. ¿Qué agregó `expo prebuild` al `AndroidManifest.xml` y de dónde lo sacó?

Aparecen los de ubicación (ACCESS_FINE_LOCATION y ACCESS_COARSE_LOCATION), que vienen del plugin de expo-location, además de INTERNET y VIBRATE (este último por expo-haptics). Expo los agrega solo según las librerías que usa la app.    

5. ¿Qué hace la app si niegas el permiso de ubicación y por qué es importante?

La app no se rompe: muestra el mensaje "Sin permiso de ubicación" y el catálogo sigue funcionando normal, solo que sin las distancias.
