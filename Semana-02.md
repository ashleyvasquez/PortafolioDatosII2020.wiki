# 18/02/2020
# Actividades:
* Pasa un compañero a repasar lo que vimos la semana pasada.
* Tareas: 1.Como se manejan las llamadas recursivas en el stack 2. Diferencia entre malloc y calloc
### Memory Layout
»Buscar la imagen
### Stack:
* Es una pila LIFO.
* Cada frame es una llamada de una función.
* Contiene:
    1. Espacio para variables dentro del método.
    2. Línea de retorno.
    3. Argumentos o parámetros del método.
* Interactúa **indirectamente** con el programador cuando se hacen llamadas a metodos o funciones.
* Variables bien conocidas

### Heap:
* Asigna, redimensiona y libera memoria.
* API para comunicarse con el heap:
    1. Malloc: Reserva memoria.
    2. Calloc: Reserva memoria.
    3. Realloc: Reasigna memoria.
    4. Free: Libera memoria.
* Interactúa **directamente** con el programador con los punteros.
* Si una variable no se libera va a seguir reservada y hay perdida de memoria (memory leak).
* El problema es que se fragmenta la memoria por lo que posteriormente se va a necesitar compactar la memoria para que los espacios de memoria vacíos queden juntos, sin embargo es un proceso caro.


# Diferencias entre Heap y Stack:
## **Heap:**                                        
* Largos bloques de memoria                   
* Estructuras grandes                      
* Variables globales                           
* Estructuras que crecen dinámicamente (Listas)

**Ventajas:**
* Tiempo de vida. 
* Tamaño.

**Desventajas:**
* Mas trabajo.
* Mas propenso a tener errores.

## **Stack:**
* Variables pequeñas
* Variables que no crecen
* Variables locales

**Ventajas:**
* Eficiente en tiempo. 
* Copias locales.

**Desventajas:**
* Corto tiempo de vida: Solo existe en un scope especifico.
* Comunicación restringida: No puede comunicar con el caller desde el callee.


# Punteros
* El programador manipula la memoria.
* Apunta a un espacio de memoria donde está guardado el valor.
* Es un tipo de dato especial.
* El espacio de un puntero es siempre el de un integer.
* Se especifica el tipo de dato para saber el espacio al que se va a apuntar.
* _&_ : Asignar el valor a un puntero.
* _*_ : Obtener el valor de un puntero.
* Es importante inicializar siempre los punteros.
* Dereferenciar un puntero: Obtener el valor al que apunta.

