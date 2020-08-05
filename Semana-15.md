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