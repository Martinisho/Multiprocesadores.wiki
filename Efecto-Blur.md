El objetivo de esta actividad es poder aplicar un efecto de blur haciendo uso de la técnica de promedios.
En este caso lo que se implemento es una máscara de tamaño nxn que guarda los valores promedio alrededor de un pixel. para que esto funcione es necesario que el valor de n debe ser impar.

Dependiendo del valor de la máscara es la intensidad con la que se mostrara el efecto de blur. En este caso usamos 4 imágenes para demostrar como progresa este efecto con los valores de mascara 3x3, 5x5, 7x7 y 11x11.

Primera imagen con una máscara de 3x3:

![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Haachama.bmp)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Blur_tst_1.bmp)

Segunda imagen con una máscara de 5x5:

![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Thyplosion.bmp)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Blur_tst_2.bmp)

Tercera imagen con una máscara de 7x7:

![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Rushia.bmp)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Blur_tst_3.bmp)

Cuarta imagen con una máscara de 11x11:

![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/FF.bmp)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/Blur_tst_4.bmp)

Como podemos ver en las imágenes anteriores el efecto no es tan distinguible con las masacras de 3x3 y 5x5, a partir de la máscara 7x7 ya podemos comenzar a notar de mejor manera el efecto. 

Otra parte de esta actividad era probar el programa con una distinta cantidad de hilos para ver cuál era la cantidad Optima de hilos para poder correr esta implementación. En las siguientes imágenes se pueden apreciar los resultados obtenidos.

![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/WindowsTerminal_j0LbatkdCg.png)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Efecto%20Blur/WindowsTerminal_vFUIoWoLcb.png)

Tomando como referencia las actividades pasadas ya sé que la cantidad optima de hilos en mi equipo no sobre pasa los 100 hilos, lo que se acoto los resultados a valores menores de 100.

Podemos observar que el mejor tiempo fue el de 1 hilo. No estoy seguro a que se deba esto, pero de igual manera al aumentar los hilos el programa recibe errores de segmentación de memoria después de ciertas ejecuciones.
