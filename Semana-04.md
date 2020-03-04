# 3/3/2020
# Patrones de diseno:
Solución reutilizable general a un problema común en un contexto específico.
* Regularidad discernible
* Reutilizar soluciones que hayan servido en el pasado
* Una forma de resolver el problema
* Conocido a nivel mundial
* Cada patrón tiene nombre, problema, solución y consecuencias.
* Tienen propósito y alcance.
## Creacional
Encapsula el conocimiento de clases concretas y oculta como se crean las instancias.

**Builder:**
Separar la construcción de un objeto complejo.

## Estructural
Composición entre objetos y clases para lograr estructuras mas grandes o para poder agregar nuevas funcionalidades.

**Facade:**
Interfaz unificada de un conjunto de interfaces complejas
_Aplica cuando":_
* Proveer una interfaz simple al cliente
* Hay muchas dependencias entre los clientes y el subsistema.

**Adapter:**
Dos clases u objetos incompatibles puedan trabajar juntos.

## Behavioral Patterns
**Observer**

Ejemplo del libro en la biblioteca.

_Aplica:_
1. Cuando una abstracción tiene dos aspectos:uno depende de otro.
2. Muchos dependen de uno.
3. Necesita notificar a los otros pero no saben cuántos son ni los otros saben cuántos otros son.
4. Cuando un objeto debe notificar otros sin saber cuando me están referenciando
_Consecuencias:_
*Desacoplar: Eliminar una dependencia

**Cadena de responsabilidad:**

_Propósito:_

Evita el acoplamiento entre el que envía y el que recibe.
Ejemplo Call Center

_Aplica:_

1. Un request puede ser atendido por varios
2. Cuando no se especifica el receptor

_Consecuencias:_
1. Elimina el acoplamiento.
2. Permite distribuir responsabilidad entre los objetos.
3. Existe la posibilidad de que una solicitud no sea atendida.
