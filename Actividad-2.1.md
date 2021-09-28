El objetivo de esta actividad es el poder generar el histograma en RGB y escala de grises para una imagen.
Para poder realizar esto haremos uso del programa que se nos proporciono en clase. En las siguientes líneas de código podemos observar los pasos necesarios para generar los datos que se usaran para graficar el histograma:

      
      //Lectura de la imagen
      while(!feof(image)){
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      // Devuelve los valores RGB de todos los pixeles
      //fprintf(data, "%d    %d     %d\n", b,g,r);
      pixelb[b]++;
      pixelg[g]++;
      pixelr[r]++;

      unsigned char pixel = 0.21*r+0.72*g+0.07*b;
      pixelgray[pixel]++;
      // Devuelve los valores en escala de grises de todos los pixeles
      //fprintf(data, "%d \n", pixel);

Como podemos observar en el código vamos leyendo el archivo de imagen y obteniendo los valores RGB de cada pixel y luego los clasificamos en 3 arreglos dependiendo del valor entre 0 a 255 que tengan. Mas abajo hacemos la conversión de los pixeles a su correspondiente escala de grises y de igual manera guardamos el valor dependiendo su magnitud en un arreglo. Estos arreglos guardan la frecuencia de cada valor de color. 

Para poder comprobar que los valores fueran correctos, En los comentarios podemos ver secciones de código que guardan en un archivo de texto las magnitudes RGB y de escala de grises de cada píxel. Como en este caso usamos una imagen de 400x400. Ese archivo de texto tendrá 160000 datos por cada color. Al pasar de estos datos a Excel se usó la herramienta de análisis de datos para obtener sus frecuencias y así compararlas con las que obtuvimos del programa. 

Después de esto se graficaron las frecuencias obteniendo los histogramas de color de la imagen, para verificar los resultados se utilizó una herramienta online para generar histogramas, a continuación se pueden observar los resultados:

Imagen para analizar:
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Haachama.bmp)

Histograma rojo:
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Hist_R.png)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Web_hist_R.jpg)

Histograma verde:
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Hist_G.png)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Web_hist_G.jpg)

Histograma azul:
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Hist_B.png)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Web_hist_B.jpg)

Histograma escala de grises:
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Hist_GS.png)
![](https://github.com/Martinisho/Multiprocesadores/blob/main/Actividad%202.1/Web_hist_GS.jpg)

