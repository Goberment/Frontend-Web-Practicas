# Práctica 22 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

## Preguntas

-Ejercicio 1

**Si el formulario ya valida, ¿por qué también valida el servidor?**

Porque el formulario solo está en el navegador, y ahí cualquiera puede saltárselo: con Postman, con la consola o cambiando el código de la página. El servidor es el que protege los datos de verdad, así que no puede confiar en que el front ya revisó. El formulario valida para que el usuario vea el error rápido y sin esperar; el servidor valida porque es la última barrera.

**¿Por qué `httpResource` para leer y `HttpClient` para crear, editar y eliminar?**

httpResource es ideal para leer: pide los datos solito, guarda el estado (cargando, error, listo) y se vuelve a pedir si cambia algo. Pero crear, editar y borrar son acciones que se disparan cuando el usuario da clic, no cuando la pantalla carga. Para eso es más natural HttpClient: mandas la petición en el momento justo y reaccionas a la respuesta (navegar, mostrar errores).

**¿Qué pasa si se olvida el `subscribe()`?**

No pasa nada, o sea, la petición nunca se manda. Los observables de HttpClient son perezosos: solo hacen la petición cuando alguien se suscribe. Sin subscribe() el botón parece que funciona, pero en la pestaña Red no aparece ningún POST.

- Ejercicio 2

**¿A qué pieza de React corresponden las rutas hijas (`children`), el interceptor y el guardia?**

-Rutas hijas: en React Router son las rutas anidadas con un <Outlet /> dentro del layout, igual que el panel con su router-outlet.
-Interceptor: en React no hay uno igual; lo más parecido es un interceptor de Axios (axios.interceptors) o una función propia que envuelve fetch y le agrega el token a todas las peticiones.
-Guarda: un componente "protector" que revisa si hay sesión y, si no, hace <Navigate to="/login" />; si sí, muestra a sus hijos.

**¿Cuándo se ejecuta el guardia y por qué `salir()` tiene que navegar al login?**

La guarda corre cada vez que se intenta entrar a una ruta que protege por ejemplo al abrir /clases. Pero solo revisa en ese momento si el usuario ya está dentro y borras la sesión, la pantalla no se entera sola y se queda ahí. Por eso salir() borra la sesión y además navega al login, así la persona ve que ya salió y no se queda en un panel al que ya no tiene permiso.

- Ejercicio 3

**¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?**

Mira si llega un id en la ruta. En /clases/nueva no hay id, entonces es una clase nueva y manda POST. En /clases/:id/editar sí hay id, entonces carga la clase con ese id, llena el formulario con patchValue y al guardar manda PATCH. Es el mismo formulario y la misma función guardar(), solo cambia ese if.

**¿Por qué el estado del formulario no se puede observar con un `computed()`?**

Porque el formulario reactivo FormGroup no está hecho con signals: sus valores y su estado dirty, valid..., cambian por dentro sin avisarle a Angular de la forma que computed() entiende. Un computed() solo se recalcula cuando cambia un signal que leyó, y como el formulario no es un signal, nunca se enteraría. Por eso en el código la guarda llama a puedeSalir() justo cuando hace falta, en vez de depender de un computed().

**¿Qué diferencia hay entre `canActivate` y `canDeactivate`, y qué casos no cubre la guarda de salida?**

canActivate decide si puedes entrar a una ruta por ejemplo, solo el admin entra al panel. canDeactivate decide si puedes salir de ella por ejemplo, avisar que tienes cambios sin guardar.

