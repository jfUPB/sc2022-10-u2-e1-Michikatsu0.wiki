## Explicacion de getArray()
![](https://github.com/jfUPB/sc2022-10-u2-e1-Michikatsu0/blob/master/problem1/Captura%20de%20pantalla%202022-03-05%20214553.png?raw=true)
* Inicialmente para construir el Array se necesitó una variable que es el buffer de recepcion de la entrada del usuario _**bufferArray[MAX]**_, seguidamente se necesitó de fgets para que el usuario entre el valor del tamaño del arreglo _**size**_ para luego ser trasformado en un numero con _**sscanf()**_ y a su misma ves esta funcion asigno el valor convertido a la variable _**size**_ de la estructura del arreglo. Por consiguiente se tuvo que reservar el espacio en memoria desde donde se iniciara a guardar el contenido del arreglo. Por ultimo, se necesitaba agregar los valores del arreglo con la funcion _**fgets()**_ para luego convertir cada data en un entero y asignarlo a su posicion correspondiente en el arreglo.

## Explicación de arrayCommon()
![](https://github.com/jfUPB/sc2022-10-u2-e1-Michikatsu0/blob/master/problem1/Captura%20de%20pantalla%202022-03-05%20214635.png?raw=true)
* Inicialmente se necesita
Para poder comparar las estructuras necesitaba recorrer los arreglos dentro de ellas, para hacerlo utilice el **arrIn1->size" y el "arrIn2->size** para acceder a los respectivos tamaños de los arreglos de ambas estructuras de datos y compararlas mediante **if (arrIn1->pdata[i] == arrIn2->pdata[j])**.
Luego antes de asignar el valor que se repitio en el arreglo