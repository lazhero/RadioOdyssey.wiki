### A continuación se explicarán las estructuras de datos utilizadas en este proyecto

***
### Lista Doblemente Enlazada

***
## ¿Que es una lista doblemente enlazada?
Es una estructura de datos donde estos (sus nodos) poseen una referencia del nodo que los sigue y el que les antecede, por lo cual el movimiento de corrimiento es más dinámico en ambas direcciones.
## ¿Porque la implementamos?
Era necesario en multitud de partes contar con una estructura de datos que permitiera el uso dinámico de multiples datos
ejemplos como: formulación de directorios de archivos, lectura de la metadata, visualización de items, entre muchos más
## ¿Como la implementamos?
Empieza con la clase nodo que contiene una referencia de un nodo adelante y otro atrás de él, tal y como se demuestra a continuación

`class DoubleNode {`
  `private:`
      `T *Data;`
      `DoubleNode<T> *Front;`
      `DoubleNode<T> *Back;`




