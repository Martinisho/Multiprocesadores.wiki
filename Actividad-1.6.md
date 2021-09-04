Para esta actividad vamos a realizar la comparación entre un programa que resuelve 4 ecuaciones de manera secuencial y uno que las resuelve haciendo uso de TLP (Task Level Parallelism).

En la siguiente imagen se muestran los parámetros y las ecuaciones a resolver.

![Imagen que muestra las ecuaciones y sus parametros](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%201.6/Ecua.png)

La solución de cada programa será escrita en diferentes archivos de texto correspondiente a cada ecuación, estos archivos pueden ser consultados en la respectiva carpeta.

Elapsed time con hilos = 18.23 segundos.
Elapsed time secuencial = 23 segundos.

Como pudimos ver en los resultados la diferencia fue de varios segundos, esto tal vez no parezca significativo. Pero en el caso de las aplicaciones computaciones que usualmente se mueven en valores de nano o micro o milisegundos una diferencia de varios segundos puede significar que estamos desperdiciando tiempo de procesador que puede usarse en otra cosa.
