## Algoritmo de ordenamiento QuickSort

Este algoritmo de ordenamiento es uno de los más eficientes y por ende más utilizados actualmente. Primeramente se escoge un elemento pivote para luego comparar los valores previos y posteriores al pivotes y situarlos en la mitad que les corresponden. Una vez que los índices se cruzan se vuelve a repetir el proceso recursivamente para cada una de las mitades de la lista.


## Algoritmo de ordenamiento BubbleSort

Este algoritmo consiste en empujar el mayor hacia el final de la lista. Se revisa cada elemento de la lista para verificar si se encuentran ordenados, en caso de que no sea así, se intercambian las posiciones. Sin embargo, es necesario recorrer la lista varias veces para ordenar completamente la lista.

## Algoritmo de ordenamiento RadixSort

Este algoritmo de ordenamiento se basa en la base en que se encuentran los dígitos. Se deja de ver el elemento como una unidad indivisible. El radixSort divide cada uno de sus dígitos en cada uno de sus dígitos y los ordena para cada uno de estos. 



## DocumentReader 

Este método es utilizado para insertar cada una de las palabra de cada documento agregado a la biblioteca al árbol binario. A partir del documento parseado se  verifica si la palabra no existe dentro del árbol para incluirla. Luego se valida si el documento de donde se obtuvo la palabra no encuentra dentro de las concurrencias de la palabra para agregarlo y por último se incluye la posición de la palabra dentro del texto. 







## VerifyFormat 

Por medio de este mérodo se verifica cual de los tres formatos disponibles en la aplicación pertenece el documentos para así llamar al método que cuenta con las bibliotecas correspondientes para realizar el parseo para cada uno de los tres tipod de documentos.


## SearchPhrase

Para realizar las búsquedas por frases, primeramente se parsea la frase y se obtiene la lista de concuerrencias de la primera palabra de la frase, a partir de esta lista se comienzan a buscar la frase. A partir de las lineas en donde se encuentra la primera palanbra, se comienza a verificar si se encuentra el resto de la frase, en caso de no ser así, se continua veirficando en las siguientes líneas.

## UpdateDocuments

Primeramente se verifican cuales documentos seleccionó el usuario para actualizar y se eliminan tanto de las palabras del árbol binario como de las concurrencias donde se encuentra el documento, luego este se vuelve a indizar para que esta vez incluya los cambios realizados por el usaurio.