# Análisis de algoritmos

# 12/5/20
## Seguimos con el tema de Anàlisis de algoritmos y realizamos apuntes.
## Complejidad de tiempo
Puede ser la cantidad de operaciones básicas matemáticas que realiza
### Velocidad de reloj
Cuantas instrucciones por ciclo de reloj o  por segundo

Cantidad de instrucciones elementales vs instrucciones complejas

### Instrucciones de tiempo constantes 1T

Valen un T y el valor de T es dependiente de la arquitectura.

**Instruccciones elementales:** Suma,resta, multipliacion.. siempre toma la misma cantidad de tiempo
**Operaciones de corrimiento:** <<,>>
**Operadores Lògicos:** ==, !=, and, or
**Jumps:** valores de retorno, llamadas a mètodos..
**Accesos a estructuras indexadas**: Acceder a un elemento de una lista

* Realizamos una actividad de contar instrucciones
## Vemos el tema de Algoritmos de búsqueda 
 1. Búsqueda Secuencial
 2. Búsqueda Binaria
 3. Búsqueda por Interpolación 

## Hashing 
Mapear un conjunto grande de datos en uno más pequeño. Llave - índice 
Algunos métodos:
 1. Restas sucesivas
 2. Aritmética Modular
 3. Mid-Square 
 4. Método truncado
 5. Folding    

### ¿Cuál es el principal problema de los hash?
**Colisiones:**
 1. Dos o más llaves con el mismo índice
 2. Son prácticamente inevitables
 3. Escoger la función donde menos se den
 4. Son bastante caras

# 14/5/20

## Pathfinding
Busca la ruta más corta entre dos puntos, está basado en dijkstra.
### Forma simple
Sin obstáculos, se compara X y Y

### Random Bouncing
Cuando encuentra un obstáculo se mueve a otra posición random, es estúpido y no encuentra el objetivo.

### Object Tracing 
Bordea el obstáculo

### Breadth-First search
Ineficiente, calcula todas las celdas, movimientos horizontales, verticales y diagonales.

### Distance-First Search
El movimiento diagonal tiene mayor costo que el horizontal y vertical.

### Better Heuristic Pathfinding
Más rápido.