# Práctica 15

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

---

## Ejercicio 1

### ¿Por qué el 404 sí tiene encabezado y pie?

Porque la ruta del 404 la puse dentro del layout. El layout es como un marco que siempre trae el encabezado arriba y el pie abajo, y en el hueco de en medio se va cambiando la página según la dirección. Cuando escribes una dirección que no existe, lo que cambia en ese hueco es el mensaje de 404, pero el marco sigue igual, por eso se ven el encabezado y el pie. Si el 404 estuviera fuera del layout, saldría solito, sin nada alrededor.

### ¿Qué cambia en la pestaña Red si usas `<a href>` en lugar de `Link`?

Con Link la página no se recarga: solo cambia lo que se ve y la app le pide a la API los datos de la clase. En Red aparece solo esa petición, y no hay parpadeo. Con <a href> el navegador carga toda la página otra vez desde cero, como si abrieras el sitio de nuevo. En Red aparecen muchísimas peticiones más y pues se nota mucho parpadeo blanco al hacer clic y se nota bastante que es mas lento a diferencia de link.

---

## Ejercicio 2

### ¿En qué tipo de dato llega el id de la URL y qué pasa si no lo conviertes?

Llega como texto, aunque en la dirección se vea como número

### ¿Qué pasa al ir de `/clases/1` a `/clases/2` si el id no está en las dependencias del efecto?

Se queda mostrando la clase 1 aunque la dirección diga 2. Al cambiar de una clase a otra, la página es la misma, así que no se vuelve a cargar de cero.

