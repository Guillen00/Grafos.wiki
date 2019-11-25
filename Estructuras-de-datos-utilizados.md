**Grafos**

Los grafos serán la estructura fundamental en la cual estará basado el proyecto, ya que estos serán los encargados de almacenar toda la información a utilizar. Básicamente, Un grafo es un tipo de árbol, que consiste en un conjunto de nodos (también llamados vértices) y un conjunto de arcos (aristas) que establecen relaciones entre nodos. Este puede ser implementado mediante una matriz o una lista enlazada. En este caso lo implementaremos mediante listas enlazadas

**Listas Enlazadas**

En el caso de la lista es una estructura de suma prioridad en el desarrollo del programa ya que como se dijo anteriormente, implementaremos los grafos mediante listas, puesto que nos resulta mas cómodo. Así, los nodos representaran a cada uno de los teléfonos, mientras que las aristas que los unen representaran la duración de cada llamada

**Documento csv**
Los archivos CSV (del inglés comma-separated values) son un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas y las filas por saltos de línea. Este será usado para almacenar los datos del grafo, para luego ser importado desde la página web para su posterior visualización en ella. 

**Patrón de diseño**

El patrón de diseño usado para la realización de este proyecto ha sido facade o fachada: la lógica de este patrón es crear una interfaz que permite relacionar todos los componentes del sistema, los cuales al ser un poco complejos y por lo general inentendibles por parte del usuario, no es necesario, ni seguro que este los visualice o tenga acceso a ellos, por ende se crea una interfaz que simplificara todas las funciones del sistema, para que el usuario pueda interaccionar con el de una manera simple y rápida y segura. En resumen este patrón simplifica el uso de sistemas complejos con tareas redundantes, ademas de ocultar al cliente la complejidad real del sistema y reduce el acoplamiento entre el subsistema y los clientes.

otros por definir...
