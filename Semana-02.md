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

# 20/02/20
# Actividades:
* Realizamos varios ejercicios de punteros en parejas

* Es importante inicializar siempre los punteros.
* Si se Dereferencia un puntero en NULL da un error en runtime.
* Dereferenciar un puntero: Obtener el valor al que apunta.

## Realizamos una actividad en parejas para comentar que imprime el siguiente código:

`int data = 55;
int* dataPtr = &data;
printf(data);
printf(dataPtr);
printf(*dataPtr)`

* Imprimió lo siguiente:
1. 55
2. Dirección 
3. 55

## Sharing en punteros.
* Cuando más de un puntero apunta a la misma data.
* Puede ser Shallow Copy o Deep Copy.

**Shallow Copy:**
El segundo puntero copia la dirección a la que apunta el primer puntero, por lo que los dos apuntan al mismo espacio de memoria.(por referencia)

**Deep Copy:**
El segundo puntero copia la data a la que apuntaba el primer puntero, puede ser Memcpy o Strcpy.(por valor)

## Paso de parámetros:

**Por referencia:** Pasa la referencia del valor.

**Por valor:** Pasa en sí el valor.

malloc: pido memoria y cuantos integers quiero reservar y me devuelve un puntero o un null si no lo pudo reservar
free:le paso un puntero y me libera el espacio donde esta el puntero.

**Callee:** Recibe la referencia.

**Caller:** Puede ver los cambios hechos por el Callee

### Garbage collector:
**Fase de marcado:** Marca las celdas utilizadas.

**Fase de reclamo:** Las que no se marcaron se pueden utilizar.

* Nos asignan la tarea de investigar para que sirve el operador "->"












