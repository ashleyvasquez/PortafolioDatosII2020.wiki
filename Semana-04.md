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

## De comportamiento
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

# 5/3/2020
## Calidad en el software

* QA, QC y Testing
* QA y QC son los dos importantes. 

### Quality Assurance

Actividades diseñadas para asegurar que el **proceso** de desarrollo o de mantenimiento es adecuado y tiene como objetivo garantizar que se cumplan los objetivos del sistema.

->Auditorías

### Quality Control

Conjunto de actividades diseñadas para evaluar el **producto** que se está diseñando.

->Testing


### Testing

Una de las actividades de QC

* Estándares de calidad
* Requerimientos funcionales: Qué debe hacer el sistema
* No funcionales: Cómo debe hacerlo
* Test Driven Design: Casos de prueba 
* Testing de caja negra: Se hace probando con inputs y outputs.
* Testing de caja blanca: Se enfoca en ejecutar la mayoría del código para probar los flujos del programa.
* Tipos de prueba: Instalación. compatibilidad, aceptacion, Alpha, Beta, Funcional, accesibilidad.
* Niveles a los que se puede aplicar testing: unit testing, integration testing, system testing.
* Unit testing: Solo en testing de caja blanca, es un método que invoca otras clases de código.


**Design smells**

* Rigidez: Difícil de hacer cambios.
* Fragilidad: Al hacer cambios el programa se rompe en varias partes.
* Inmovilidad: Difícil de obtener módulos individuales.
* Complejidad innecesaria.
* Repetición innecesaria.
* Opacidad: Código muy difícil de entender.


**ISO/IEC 9126-1 Software Quality**

Define atributos internos y externos

Funcionalidad, confiabilidad, usabilidad, eficiencia, manteneabilidad y portabilidad.

Internos: son relacionados con la estructura y atributos estáticos.

Externos: Cómo el sistema debe comportarse ante ciertas circunstancias.
