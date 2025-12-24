# HOUR
Esta clase nos permite hacer contadores en formato de horas (horas:minutos:segundos). Como parámetros tiene estos tres elementos y son de tipo uint8_t.

### Constructor
Existen dos constructores. Por un lado, hay uno sin parámetros que sirve para iniciar la hora en 00:00:00. Y por otro lado, hay otro para dar tu un valor específico:
```
Hour();
Hour(int hours, int minutes, int seconds);
```

### Copy
Sirve para hacer una copia de una hora sobre otra variable de este tipo (sin que sean la misma). Debe ponerse `nuevaHora.copy(horaACopiar)`

### Métodos Set
Son métodos que sirve para poner un valor arbitrario a las horas, minutos o segundos

### Métodos Add
Son métodos que sirve para añadir n instantes (en la unidad correspondiente) a las horas, minutos o segundos

### Métodos Get
Son métodos que devuelven las horas, minutos o segundos

### Is Before
Devuelve true si la hora que llama a la función es anterior (menor) que la hora pasada como parámetro. La llamada es: `bool isBefore(Hour otherHour);`

### Is After
Devuelve true si la hora que llama a la función es posterior (mayor) que la hora pasada como parámetro. La llamada es: `bool isAfter(Hour otherHour);`

### Is Between
Este método evalúa si una hora dada está comprendida dentro de un rango temporal [Inicio - Fin]. Su principal característica es la capacidad de manejar intervalos que atraviesan el cambio de día (cruce de medianoche). Normalmente, se verifica que la hora sea mayor que el inicio y menor que el fin. Sin embargo, si la hora de fin es numéricamente menor que la de inicio (e.g. rango de 23:30 a 01:20), el método interpreta esto como un salto al día siguiente. En este escenario, cualquier hora posterior a las 23:30 o anterior a la 01:20 será considerada válida (retornando true). La llamada al método se hace: `bool isBetween(Hour firstHour, Hour secondHour);`

### To String
Convierte la hora en un String para poder escribirla por pantalla. `String ToString();`


[Volver a la página general de programación del microporcesador](Programacion_Micro)