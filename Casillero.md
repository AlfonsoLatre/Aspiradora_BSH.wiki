# CASILLERO
Esta clase sirve para crear una cuadrícula de la superficie recorrida. Entre los define están el tamaño de la cuadrícula que se genera. Como parámetros del objeto tiene la cuadrícula (celdas) y en cada celda se almacena el número de veces que se ha pasado por esa casilla. El otro parámetro es el tamaño en m2 de cada celda.

Los métodos son:
### Set Celda
Es un método privado que se encarga de cambiar el valor de una de las celdas.

### Constructor
Este método crea un obejto y se le debe pasar como parámetro el tamaño del lado de cada celda (en metros). Si no se indica nada, se considera un lado de 0.3 m. La llamada es: `Casillero(float L);`

### Reset
Pone a 0 todas las casillas. La llamada es: `void reset();`

### Add Celda
Suma 1 al valor de la celda que se le indica por parámetros( `void addCelda(int x, int y);`)

### Get Cell
Devuelve el valor de la celda que le indicas por parámetros (`uint8_t getCell(int x, int y);`)

### Get Number of Rows
Devuelve el número de filas que hay en la cuadrícula. La llamada es `uint8_t getNumRow();`

### Get Number of Columns
Devuelve el número de columnas que hay en la cuadricula. La llamda es `uint8_t getNumCol();`

### Funciones para procesamiento de datos
Son funciones que no se usan. Te devuelven parámetros para las estadisticas como el número de metros recorridos o el número de casillas por las que has pasado.



[Volver a la página general de programación del microporcesador](Programacion_Micro)