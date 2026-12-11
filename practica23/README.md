# Práctica 23 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

## Preguntas

-Ejercicio 1

**¿Qué diferencia hay entre un signal y un Observable?**

Un signal siempre tiene un valor guardado: lo lees cuando quieras y la pantalla se actualiza sola cuando cambia. Un Observable es más bien un flujo de cosas que van llegando con el tiempo letras tecleadas, respuestas del servidor. No guarda un valor, y tienes que suscribirte para recibirlas. Por eso toSignal sirve de puente: toma el flujo y lo convierte en un valor que la pantalla puede leer fácil.

-Ejercicio 2

**¿Qué problema evita `switchMap` y qué pasaría con `mergeMap`?**

switchMap evita que una respuesta vieja se cuele y pise a la nueva. Cada vez que el usuario escribe algo nuevo, cancela la petición anterior y se queda solo con la última. Con mergeMap todas las peticiones siguen vivas al mismo tiempo. Si la de «yo» tarda más que la de «yoga», llega después y te pone en pantalla resultados de algo que el usuario ya no está buscando.

**¿Qué pasa si se quita `catchError` y la API se apaga?**

El error lo rompe y ya no se recompone. Aunque prendas la API otra vez, el buscador deja de responder, y recargar() tampoco sirve, porque como esta roto ya murió como por ejemplo cuando se rompe un tubo y no funciona. Con catchError el error se vuelve un resultado normal con su mensaje, la tubería sigue viva y la siguiente búsqueda sí funciona.