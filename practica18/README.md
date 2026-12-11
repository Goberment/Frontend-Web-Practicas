# Práctica 18

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

## Preguntas

### Ejercicio 1

**¿Cuánto se ahorró y por qué el ahorro es pequeño en esta aplicación?**

Se ahorraron como 5 kB (de 327.71 kB a 322.81 kB), o sea más o menos el 1.5 % aproximado. Es poquito porque las páginas de mi app son bien chiquitas, cada una pesa entre 1 y 2 kB. Lo que de verdad pesa son React, el router, Axios y Zustand, y todas las páginas los necesitan, así que se quedan en el archivo principal y no se pueden separar. Dividir por página sirve más cuando las páginas son grandes o usan librerías pesadas que solo usa una de ellas. Aquí lo que sí se nota es que cada página se baja hasta que entras a ella.


**¿Por qué falla la API si el preview corre en el puerto 4173?**

Porque el backend solo deja pasar a las paginas que vengan de http://localhost:5173. Porque?, por que para el navegador, cambiar de puerto es como ser otro sitio, otra pagina, asi que la pagina del 4173 es un desconocido y la api no lo tiene en su list, la api puede llegar a recibir peticiones y responderla, pero el navegador bloquea la respuesta y manda un error a la consola.

### Ejercicio 2

**¿Cuándo conviene un contexto y cuándo un store?**

 Un "contexto" va bien para cosas que casi no cambian y que mucha gente necesita, por ejemplo la sesion quien enta casi nunca cambia, es raro el caso. Un "store" va mejor cuando son datos que cambian mucho, que cambian seguido y se usan en varios lados, como por ejemplo en este caso las inscripciones.

