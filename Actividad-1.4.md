Martin Octavio Garcia Garcia

A01328971

Actividad 1.4

Cuando desarrollamos aplicaciones es necesario conocer las especificaciones del equipo con el que trabajamos, ya que de esta manera podemos saber cuales serian las limitantes que debemos de tomar en cuenta a la hora de diseñar cualquier tipo de aplicación. Para este caso tomaremos como referencia un equipo de la gama Surface pro-7 de Microsoft, que cuenta con:
•	Procesador: Intel I5-1035G4
•	8GB de memoria RAM
•	4 núcleos y 8 Hilos

Estas especificaciones nos servirán para darnos una idea del rendimiento general del equipo cuando comparemos su rendimiento al ejecutar un programa implementado en lenguaje c (intregral_hilos.c) que se encargara de calcular el numero pi a través de una sumatoria haciendo uso de OpenMP, la salida de este programa serán dos datos de tipo double, uno será la aproximación al valor de pi y el otro será el tiempo de ejecución del programa.
El dato del tiempo de ejecución nos servirá para poder darnos una idea del rendimiento del equipo usando distinto numero de hilos, y así ver que diferencias se pueden apreciar entre más incrementan los hilos. Para poder hacer esta comparación tabularemos los datos de la cantidad de hilos y su respectivo tiempo de ejecución, para así poder generar una tabla con los resultados.

![Tabla con los tiempos de ejecucion correspondiente a cada hilo](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%201.4/Tabla_hilos.png)
![Grafico que muestra el resultado del ejercicio](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%201.4/Grafica_Hilos.png)
  
En la gráfica anterior podemos observar como el tiempo de ejecución mas corto cuando se usaron entre 12 y 14 hilos después de ese valor se pudo observar un aumento del tiempo de ejecución, esto podría significar que nuestro programa pierde rendimiento cuando usamos mas del doble de los hilos físicos de nuestro procesador. Pero esto es solo una hipótesis y la manera más fácil de validarla seria aumentando mucho mas el número de pruebas.
Otras comparaciones pueden ser consultadas en el documento drive : https://docs.google.com/presentation/d/1Drh4VbGf7hMw1Rf3n-CZkNw6RiyKG5T-MIz9C855Pn4/edit?usp=sharing
En este documento podemos observar el resultado de otros compañeros y ver como fueron los comportamientos en sus respectivos equipos.

De esta actividad puedo concluir que es importante hace pruebas del rendimiento del equipo que estas usando para desarrollar una aplicación, ya que a veces podemos estar usando configuraciones que no son optimas y generar programas poco eficientes cuando de tiempo de ejecución se trata el cual es un aspecto muy importante cuando usas sistemas en tiempo real que trabajan en paralelo.
