El OIJ ha solicitado el diseño y la implementación de un REST API que les permita
modelar grafos para el análisis criminológico de casos. El OIJ busca utilizar este API como la capa
fundamental de sus sistemas.

El API debe almacenar todo en memoria, no se requiere almacenar datos en archivos. 
Como parte del trabajo, se deberá implementar una aplicación a manera de PoC para el OIJ. Deberá desarrollar
una aplicación web que permite importar un archivo CSV y construir el grafo implícito en el archivo utilizando
el API. Debe verse el grafo visualmente utilizando alguna biblioteca en JS para este propósito.

El CSV a importar en esta aplicación, debe contener la información que simula llamadas telefónicas entre
personas. Cada línea tiene lo siguiente: teléfono1, teléfono2, duración

El grafo se construye de forma tal que cada nodo es un teléfono y su arista tiene una magnitud designada
por duración. Si hay varias llamadas del mismo telefono1 a un mismo telefono2 se debe sumar la duración
de todas las llamadas para establecer el peso de la arista. El grafo es un grafo dirigido.

La aplicación debe permitir visualizar el grado entrante y saliente de cada nodo tanto en la visualización como
en una tabla rankeada de menor a mayor (promediar grado entrante y saliente). También permite seleccionar
un par de nodos y calcular la ruta más corta entre ambos.

La aplicación permite eliminar nodos, agregar nodos, actualizar nodos, agregar aristas, ,eliminar aristas,
actualizar aristas. Es decir, debe permitir usar todos los APIs definidos