# Sensor Distancia
Esta clase nos permite controlar un sensor de distancia de tipo Adafruit_VL6180X. El cual, se comunica via I2C. Esta clase tiene dos constantes (m y b) que nos permiten pasar del rango registrado a una distancia en cm.

Además, tiene los siguientes parámetros:
1. Un parámetro Wire que sirve para hacer la comunicación I2C
2. Un parámetro Adafruit_VL6180X que nos permite actuar con la librería del mismo
3. Un parámetro lux que mide la cantidad de luz que hay (aquí no se usa)
4. Un parámetro range que guarda el rango ("distancia no normalizada") al que está el objeto
5. Un parámetro rangeBuffer que guarda 10 muestras de range (se explica más a fondo en ask_distance)
6. Un parámetro status que indica si ha habido algún error en la medida

En cuanto a los métodos, tenemos los siguientes:

### Constructor
Crea el objeto y debe pasarsele como parámetro un puntero de tipo TwoWire donde indique que pines se van a usar para la comunicación I2C

`Sensor_Distancia(TwoWire* wireExt);`

### Begin
Inicia el sensor y devuelve true si puede hacerlo o false si ha dado algún error. `bool begin();`

### Ask Distance
Este método se encarga de comunicarse con el sensor para recibir los datos. Debido a que no es algo extremadamente preciso, se hacen 10 muestras y ordenan de menor a mayor. Tras esto se coge la del medio. Es decir, se hace la mediana para así evitar los picos que suelen tener estos (y otros) sensores.

El método almacena este range internamente pero no te lo devuelve. Lo único que devuelve es true o false si ha podido hacer la medida o no. La llamada es: `bool ask_distance();`

### Get Error
Te devuelve un String explicando que error ha dado. `String get_error();`

### Get Range
Te devuelve el rango como un uint8_t. `uint8_t get_range();`

### Get Distance
Este método te devuelve un float que se calcula de la siguiente forma: m*range+b. El valor de m y de b se han calculado a través de hacer varias muestras a distintas distancias e interpolar.

**AUN NO SE HA HECHO ESTA INTERPOLACIÓN, CUANDO SE HAGA AÑADIR AQUÍ LOS VALORES Y GRÁFICAS DE MATLAB**

La llamada a la función es `float get_distance()`


[Volver a la página general de programación del microporcesador](Programacion_Micro)