# 11/02/2020
## Actividades:
1. El profe se presenta y leemos el plan de estudios.
2. Realizamos un simulacro de emergencias.
3. Nos presentamos.
4. Realizamos una actividad en grupos para recordar conceptos.

# 13/02/2020
## Actividades: 
1. Realizamos una actividad en grupos para leer cada grupo un tema diferente de la Gestión de Memoria y luego compartirlo.
## Apuntes
### Sistema Operativo:
Software, se sitúa por encima del hardware, procesa información, gestiona procesos, la memoria, el disco y los dispositivos de entrada y de salida.
### Gestión de memoria:
Asignar y/o liberar espacio.
1. ### Sin abstracción de memoria:
Las primeras computadoras tenían solo memoria física(sin separación de la memoria física), se manejaban por un conjunto de direcciones que contenían un número de bits. Se corría el riesgo de eliminar registros de la memoria física y provocar muchos problemas. Se podía dar la multiprogramación con **intercambios** con el disco. Se utiliza la reubicación estática por medio de una llave pero era poco eficiente por el tener que realizar el calculo y por tener que actualizar las direcciones.

2. ### Bloque de Direcciones:
Noción de espacio de memoria, varios programas al mismo tiempo, se utiliza el registro base y el registro límite. Se utiliza la reubicacion dinámica. Se utiliza el intercambio con el disco duro.Tenía el problema de que necesitaba todo el programa en la memoria.
Diferencia reubicacion estática y reubicacion dinámica: Con la reubicacion estática se le sumaba la posición asignada a todas las instrucciones, Con la dinámica se hace una reasigacion por demanda.

3. ### Memoria Virtual(abstracción):
Los programas crecen, por lo que se dividen en páginas que tienen un tamaño fijo y un rango pequeño de direcciones. No se carga todo el programa en la memoria, se utiliza el MMU que convierte las direcciones virtuales en físicas. El fallo de página se da cuando se hace referencia a una dirección que no existe, para solucionarlo se crea un marco de página que sea poco utilizado y se relocaliza(algoritmo de intercambio).








  