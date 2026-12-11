# Práctica 14

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812


## Ejercicio 1

 1. ¿Por qué en la pestaña Red salen dos peticiones al cargar?

por que el strictmode de main.tsx. por que en desarrollo react pues monta y desmonta y vuelve a montar para ver si tiene efectos mal escritos asi que lo corre dos veces para pues verificar que todo este correcto 

2. ¿Qué pasa si quitas el arreglo de dependencias del efecto?

Se crea un ciclo infinito de peticiones, por que sin el arreglo lo que sucede es que el efecto corre despues de cada render, por que pides productos, guarda la respuesta en el estado y el estado provoca otro render y asi consecutivamnete se convierte en un bucle. 


## Ejercicio 2

1. ¿Qué hace `e.preventDefault()` y qué pasa si lo quitas?

Pues a lo qie vi lo que hace es que cancela el comportamiento por defecto que tiene el navegador al enviar el formulario, que es recargar la pagina por que si no estuviera al momenmto de nosotros pagar la pagina se recarga antes de terminar y se pierde todo lo escrito y no alcanzo a ver la respuesta de la api.

