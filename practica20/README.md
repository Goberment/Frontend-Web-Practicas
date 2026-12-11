# Práctica 20 

**Nombre:** Diego Francisco Montes Cruz
**ID:** 252812

Preguntas

-Ejercicio 1

**¿Qué diferencia hay entre un signal y un computed, y cuál se parece a `useState` y cuál a `useMemo`?**

Un signal es un dato que guardo yo y que puedo cambiar cuando quiera. Por ejemplo, la categoría que eligió la persona: si le da a "Cardio", yo cambio ese valor y listo. Se parece a useState de React, que también guarda un valor que se puede cambiar.

Un computed es un dato que no cambio yo, sino que se saca solo a partir de otros. Por ejemplo, las clases visibles: se calculan según la categoría elegida, y si esa cambia, se recalculan solas. Se parece a useMemo de React, que también calcula algo a partir de otros datos y lo guarda hasta que esos datos cambian.

O sea el signal es el dato de donde parto, y el computed es lo que se deduce de él.

-Ejercicio 2

**¿Qué pasa si el filtro hace `new Catalogo()` en lugar de `inject(Catalogo)`?**

Con new Catalogo() el filtro se fabricaría su propia copia del catálogo, aparte de la que usa el tablero. Entonces, cuando le diera clic a "Cardio", cambiaría la categoría de su copia, y el tablero ni se enteraría porque estaría mirando otra. Los botones se verían activos, pero las tarjetas nunca cambiarían.

Con inject(Catalogo) Angular le entrega la misma copia a todos los que la piden, así el filtro, el tablero y las tarjetas comparten los mismos datos y todo se actualiza junto. Es como tener una sola libreta que todos leen, en vez de que cada quien tenga la suya.

