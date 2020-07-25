Árbol Binario de Búsqueda

Los árboles binarios de búsqueda (BST por sus siglas en inglés) son un tipo de estructura de datos jerárquica que está compuesta por nodos, los cuales almacenan toda la información referente al tipo de objeto que el árbol contiene. Cada uno de ellos hace referencia a otros dos nodos: hijo derecho e hijo izquierdo los cuales tendrán su posición dependiendo del valor de la llave que se está tomando como referencia para almacenar los objetos, siendo el hijo izquierdo menor que su nodo padre y el hijo derecho mayor a este. Esto permite que la búsqueda de datos se logre en un menor tiempo. Este tipo de árbol fue implementado con el fin de almacenar los usuarios suscritos en la aplicación _"Cook Time"_ utilizando como referencia el correo electrónico ligado a cada uno de ellos.

Árbol AVL

El árbol AVL es un tipo de Árbol Binario de Búsqueda cuyos nodos, aparte de tener un hijo izquierdo y derecho, posee un atributo que brinda la altura del subárbol del cual es padre; esto hace que el árbol AVL posea la capacidad de "auto-balanceo" y de esta forma se logra evitar que el árbol tienda a comportarse como una lista enlazada simple. Las recetas creadas y subidas a la red social por cada uno de los usuarios serán almacenados en este tipo de árbol. 

Árbol Splay

El árbol _Splay_ o árbol biselado es un tipo de BST auto-balanceable que tiene la capacidad adicional de que los elementos accedidos recientemente se podrán encontrar más rápidamente en búsquedas posteriores mediante una función _"splay"_ la cual, ejecuta una serie de rotaciones con el fin de traer a la raíz el elemento que fue accesado de último. Este tipo de árbol fue utilizado para el almacenamiento y búsqueda de empresas.

Lista enlazada doble

Las listas enlazadas dobles están compuestas de nodos que contienen la información del tipo de objeto que se está almacenando en la lista y contiene una referencia al nodo siguiente y al anterior. Este tipo de estructura, fue utilizado para almacenar las recetas guardadas por cada uno de los usuarios en _"My Menu"_ de tal forma que se puedan ordenar de acuerdo a la fecha de publicación, puntuación y dificultad utilizando los algoritmos de ordenamiento _Bubble Sort_, _Quick Sort_ y _Radix Sort_ respectivamente.