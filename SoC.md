# SoC
Esta clase nos sirve para monitorizar el nivel de batería. Como máximo, se pueden conectar 64 elementos al sistema. Además, se declaran dos enumeraciones para facilitar el uso

### Enumeraciones
Estados de batería:
```
   enum class SoCLevel : uint8_t {
    LOW_LEVEL,
    QUARTER_LEVEL,
    MIDDLE_LEVEL,
    THREE_QUARTER_LEVEL,
    HIGH_LEVEL,
  };
```
Tipos de elementos (cargas o fuentes)
```
  enum class TypeElement : uint8_t {
    LOAD,
    SOURCE,
  };
```
### Parámetros
1. capacity: Capacidad total en mAh de la batería
2. actualCapacity: nivel de bateria actual en mAh
3. level: nivel de batería en %
4. numElements: numero de elementos conectados
5. stateElements: array que indica si los elementos están activos o no en este instante
6. powCon: array que indica el consumo de cada elemento

Además, existen los siguientes métodos:

### Find First Free
Es un método privado (no se puede acceder desde fuera) que permite encontrar la primera posición en stateElements que esté vacio para añadir allí un nuevo elemento

### Constructor
Crea el objeto, debe indicarsele la capacidad total y el nivel inicial de batería (con un elemento de la enumeración SoCLevel). Este último parámetro no es obligatorio y si no se pone se considera LOW_LEVEL. `SoC(uint16_t capacity, SoCLevel initLevel);`

### add Element
Añade un elemento al array. Se le pasa como parámetro el "consumo" y si es una carga o una fuente de energía. La función te devuelve un identificador (entre 0 y 64) que representa a este elemento dentro del array. En caso de que no haya hueco (hay ya 64 elementos) devuelve -1. La llamada es: `int8_t addElement(int16_t powerCon, TypeElement type);`

**OJO. Al añadir este elemento no empieza a consumir sino que entrada apagado.**

### delete Element
Sirve para eliminar un elemento del array. Se le debe pasar como parámetro el identifcador de la funciónn addElement. La llamada es: `void deleteElement(uint8_t charge);`

### delete All Elements
Sirve para eliminar todos los elementos de golpe. La llamada es: ´void deleteAllElements();´

### turn Off
Sirve para indicar que ese elemento no está consumiendo. La llamada es: `void turnOff(uint8_t charge);`

### turn On
Sirve para indicar que el elemento está consumiendo. La llamada es: `void turnOn(uint8_t charge);`

### calculate SoC
Este método calcula el estado actual de la batería considerando todas las cargas/fuentes que hay activas en este momento y cuanto consume. Además, debe indicarse cuanto ha pasado desde la última muestra en segundos (considera que el consumo es constante en el tiempo y que justo tras la ultima muestra se pasó a este estado de las cargas/fuentes). La llamada es: `void calculateSoC(uint8_t dt);`

### get Level
Devuelve un float con el nivel de batería en porcentaje (entre 0 y 100). La llamada es `float getLevel();`

### get Level as Enum
Devuelve un elemento de la enumeración SoCLevel según la batería que tenga. La llamada es `SoCLevel getLevelAsEnum();`

### to String
Devuleve el porcentaje de batería como un String para poder imprimirlo por pantalla. La llamada es `String ToString();`


[Volver a la página general de programación del microporcesador](Programacion_Micro)
