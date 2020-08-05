# 30/06/2020
## RAID

### RAID 0

* No tiene mirroring
* No tiene paridad
* Diferencia entre entre mirroring y redundancia: Redundancia capacidad que tiene un sistema para reponerse a errores, mirroring es la capacidad que tiene para hacer redundancia(es la técnica).
* Tiene una mejora de rendimiento 
* Espacio de almacenamiento adicional
* Permite acceso en paralelo 
* Mínimo dos discos 

### RAID 1

* Morroring 

### RAID 3 
* Divide a nivel de bytes y no de bloques 
* Mínimo 3 discos 

### RAID 
Arreglo redundante de discos independientes 

### RAID 0: 
No tiene paridad, no tiene mirroring, no tiene redundancia (capacidad de un sistema de reponerse a errores), mejora en rendimiento (se puede accesar simultáneamente a ambos discos) además permite espacio adicional de almacenamiento, necesita mínimo 2 discos  

### RAID 1: 
Mirroring, no paridad, no striping, al menos 2 discos 

### RAID 2: 
No se usa normalmente, striping en bit, los discos rotan simultáneamente, incorpora bit de paridad en discos por aparte en al menos uno de paridad 

### RAID 3: 
Striping a nivel de byte, tiene discos específicamente para paridad, todos deben rotar sincronizadamente, no se usa comúnmente 

### RAID 4: 
Striping a nivel de bloque, discos de paridad dedicada, es equivalente al raid 5, todos los discos de manera independiente, I/O pueden ejecutarse de forma paralela 

### RAID 5: 
Striping a nivel de bloque, paridad distribuida, provee redundancia, es decir, aunque un disco falle, lee rápido, escribe lento por calcula paridad, total espacio disponible, ((total disk –1) *disco duro más pequeño), entre más dispositivos es más eficiente, con la garantía de no perdida; provee redundancia pero afecta la velocidad ya que cada vez que se lee esa información se debe ir a reconstruirla, técnica XOR para reconstruir datos y crear parity  

### RAID 6: 
Striping bloque, doble paridad, tolerancia a fallos 

# 02/07/2020

## File System
User Abstraction <=OS=> Hardware

`¿Que es?` Abstracción de la información que está almacenada en el disco.

* Los files son unidades lógicas creadas por procesos.
* Un disco tiene muchos archivos.
* La información de los archivos debe de ser persistente.
* La parte del sistema operativo que permite interactuar con los archivos es el **File System**.
* Tipos: Ext2, Ext3(Linux), NTFS(Window), FAT, FAT32(DOS, Window), CDFS(CD Rom).
* Requerimentos: Persistencia, Rapidez, Tamaño, Opción de compartir, protección, fácil de usar, acceso aleatorio.
### Terminología: 
Disco: Almacenaje permanente
Sector: La unidad más pequeña de un disco o FS.
Volumen:Nombre de un conjunto de bloques.
Superbloque: Donde el FS almacena la información crítica.

### Files 
Es una abstracción que provee una forma de almacenar información en un discco de manera que se pueda leer cuando sea necesario.

### File Structure

* Byte se secuencia
* Records de tamaño fijo
* Árbol de record

### File Types
* Regular files: cotiene información del usuario
* Directorios: Archivos especiales para darle seguimiento o saber donde se encuentran los archivos.
* Archivos de caracteres especiales: Relacionado a I/O
* Binary files: Permiten ejecutar programas

### File Access
**Acceso secuencial:**
* En los primeros sistemas operativos.
* Permite leer bytes o records en cualquier orden.

### File System Implementation
**Layout de un file System**

* Master Boot Record

**Files**

* Localización continua
Problema: Fragmentación

* Lista enlazada
Problema: No hay acceso random

* I -Nodes (index-nodes):Asociar cada archivo a una estructura de datos que lista los atributos
