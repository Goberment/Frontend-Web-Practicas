# Práctica 19 

**Nombre:** Diego Francisco Montes Criz
**ID:** 252812

 Preguntas

-Ejercicio 1

**¿Qué archivo de Angular hace el papel de `main.tsx`, de `App.tsx` y de `vite.config.ts`?**

-main.tsx → src/main.ts. Es el que prende todo. Es lo primero que se ejecuta y le dice a Angular: "este es el componente principal, ponlo en la página". Igual que el main.tsx de React.
-App.tsx → src/app/app.ts (con su app.html y su app.css). Es el componente principal, el que tiene todo adentro. En mi caso es el tablero con el resumen y las tarjetas.
-vite.config.ts → angular.json. Es el archivo de configuración del proyecto: ahí se define cómo se arma y se sirve la app, qué estilos usa, dónde están las imágenes, etc. Hace el mismo trabajo que el vite.config.ts, nada más que con otro nombre.

-Ejercicio 2

**¿Por qué `clase()` lleva paréntesis y para qué sirve `track`?**

clase es como una cajita donde Angular guarda la clase que le mandan. Los paréntesis son para abrir la cajita y sacar lo que hay adentro. Si los quitas, tendrías la cajita cerrada y no la clase. Además, con eso Angular se entera de dónde se usa el dato y, cuando cambia, solo actualiza esas partes

track sirve para que Angular distinga una tarjeta de otra (yo uso el id, que es distinto en cada clase). Así, cuando la lista cambia, no borra y vuelve a hacer todas las tarjetas, sino que reutiliza las que ya tenía. Es como ponerles una etiqueta con su nombre para no confundirlas. Es obligatorio: si no lo pones, Angular marca error.

