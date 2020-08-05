# 09/06/2020
* Cuando se detiene un algoritmo genético

Cuando se encuentra un individuo cercano a los genes requeridos/esperados
Cuando se llega a una cantidad de iteraciones definida
Cuando ya no hay mutaciones
En un algoritmo genético puede no encontrarse la solución

### Selección

Se puede hacer mediante los que tengan el mayor fitness

Se puede hacer random. Un ejemplo es en el caso que se quiera analizar que sucede al omitir el fitness

### Reproducción

Se hace el cruce y Mutación/Inversión
En el cruce de los individuos se puede hacer tomando como referencia el cruce de especie biológico

### Mutación/Inversión

Se define una baja probabilidad para la mutación y una aun más baja para la inversión

Mutación: se selecciona un bit aleatorio y se le suma un uno
Inversión: se selecciona una cadena de bits aleatoria y se les cambia por el complemento

# 11/06/2020

### Algoritmos Voraces

Siempre hace la selección que luce mejor en el momento

_Características_

1. Puede o encontrar la mejor respuesta.
2. No son precisos pero son rápidos

_Ejemplo_

1. Algoritmo Dijkstra: Encontrar el camino más corto de un nodo a cualquiera de los otros

_Requisitos_

1. Set de candidatos de cada solucion creada
2. Selection function 
3. Funcion objetiva que asigne un valor a la solucion parcial.

### Algoritmos probabilísticos

Toma una decisión  con un factor random, siempre que tenga un mismo input es probable que tenga resultados diferentes.No son deterministicos.

_Categorías_
* Numéricos: 90% probabilidad de una respuesta correcta
* Las Vegas: Totalmente random, indica si es posible o no encontrar solución al problema.
* Monte Carlo: Tiene alto grado de probabilidad de encontrar la respuesta correcta y mientras más se ejecute aumenta esa probabilidad.








