# 14/07/2020
## Algoritmos de compresión 
* La compresión es útil porque reduce el uso de almacenamiento y optimiza el tiempo de referencia.

### Sin perdida
 Elimina datos redundantes, reducen los bits, la data original puede ser reconstruida a partir de la data comprimida.
* Huffman Code: Asigna códigos binarios lo más corto posibles a los caracteres que se presentan más frecuente en la data, loa que se presentan menos se le asignan códigos binarios más largos, el primer paso es obtener estadísticas de simbolos y esos se organizan en una lista de acuerdo a la probabilidad de que aparezcan en el documento, además construye un árbol.
Se ordenan en una lista de primero los que tengan menos probabilidad de aparecer.
Se toman los dos que tiene menos probabilidad, se suman y se asocian a un nodo con el nombre N1  

### Con perdida
 Reducen bits y cuando se descomprime no se obtiene el original. Lo que se utilizan son métodos que permite aproximaciones no exactas del contenido original embargo con técnicas bien diseñadas reducían la degradación del producto final. Utilizada en compresión de datos de multimedia.

# 16/07/2020
Realizamos el quiz 9

# Algoritmos de compresión
## LZ77 
Conocido como la columna vertebral de los algoritmos modernos.
### Partes
* Buffer de anticipación
* Buffer búsqueda
El primer valor corresponde al offset, el segundo la cantidad de caracteres repetidos y el tercer al valor al siguiente caracter.

## LZW

Compresion sin perdida desarrollada por Terry
Se crea sobre la marcha y de forma automática. 
Tiene parecido al LZW8 pero mas simplificado.

Se basa en tres estados