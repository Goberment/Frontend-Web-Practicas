# Práctica 21 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

Preguntas

-Ejercicio 1

**¿Qué pieza de React Router corresponde a `router-outlet`, a `routerLink` y a `routerLinkActive`?**
-router-outlet → <Outlet />. Es el hueco de la pantalla donde se muestra la página que toca según la dirección. La barra se queda fija y solo cambia lo que va en ese hueco.
-routerLink → <Link>. Es el enlace que cambia de página sin recargar todo el sitio.
-routerLinkActive → <NavLink>. Es el que se da cuenta de que estás en esa página y le pone una clase para resaltarlo. En mi barra, el enlace de la página donde estoy se pinta de verde.

**¿Por qué la ruta comodín (`**`) va al final y la ruta vacía necesita `pathMatch: 'full'`?**

El router lee las rutas de arriba hacia abajo y se queda con la primera que le sirva. La ** sirve para cualquier dirección, así que si la pongo al principio, se come todas las demás y nunca llegaría a /clases ni a /horarios. Por eso va hasta el final, como el si no encontré nada, te mando a clases.

La ruta vacía ('') es rara: técnicamente toda dirección empieza con nada, así que sin más, el router pensaría que cualquier dirección encaja con ella y me mandaría siempre a /clases. Con pathMatch: 'full' le digo solo si la dirección es exactamente vacía, o sea cuando entro a la página principal.

-Ejercicio 2

**¿Dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del `useState` de React?**

El valor vive dentro del propio formulario. Cada campo es un control que guarda lo que la persona escribe, y yo lo leo cuando lo necesito (por ejemplo f.nombre.value). Además de guardar el valor, el control sabe solito si ya lo tocaron, si es válido y qué errores tiene.

En React con useState, el valor lo guardo yo en una variable, y tengo que conectarlo a mano: ponerle el value, escribir el onChange que lo actualiza, y hacer aparte la cuenta de si fue tocado o si hay errores. En Angular todo eso ya viene incluido en el formulario, así que me ahorro ese trabajo.

**¿Qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con `hasError`?**

Si el valor es válido, regresa null (o sea, "no hay ningún problema").
Si no es válido, regresa un objeto con el nombre del error. El mío regresa { multiploDe: { n: 5, valor: 47 } } cuando la duración no es múltiplo de 5.

-Ejercicio 3

**¿Qué cambió en el servicio del catálogo y por qué ningún componente se enteró?**

Antes el servicio sacaba las clases de un archivo local que yo tenía escrito. Ahora usa un httpResource que las pide a la API (GET /clases), y además sabe decir si está cargando o si hubo un error.

Ningún componente se enteró porque los componentes nunca hablan con la API ni con el archivo, solo le piden cosas al servicio: visibles(), minutosTotales(), seleccionar(), etc. Esos nombres siguieron siendo los mismos; solo cambió de dónde saca los datos el servicio por dentro. Es como cambiar de proveedor en la cocina de un restaurante: el mesero y los clientes siguen pidiendo lo mismo de la carta.

**¿Por qué no hizo falta iniciar sesión para leer el catálogo?**

Porque en el backend la ruta GET /clases está marcada como pública (con @Publico()). El backend revisa quién eres, pero a esa ruta le dije que deje pasar a cualquiera, porque el catálogo de clases lo puede ver quien sea, sin cuenta. Iniciar sesión se pide para las rutas protegidas, como crear, cambiar o borrar cosas.

