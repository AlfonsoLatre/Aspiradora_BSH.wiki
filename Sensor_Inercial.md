# SENSOR INERCIAL
Este sensor tiene 3 integrados que son un giroscopo, un acelerometro y un magnetómetro. Con estose puede conseguir calcular el angulo girado sin importar la dervida del giroscopo (muy alta). Para ello, se aplica un filtro Madgwick (para pasar a un quaternion y a angulos R-P-Y) sobre las lecturas de los sensores.
Las variables que tiene cada objeto son:
1. Un parámetro Wire que sirve para hacer la comunicación I2C
2. Un objeto MPU que se encarga de controlar el sensor
3. Las salidas del acelerometro (ax, ay, az)
4. Las salidas del giroscopo (gx, gy, gz)
5. Las salidas del magnetómetro (mx, my, mz)
6. El quaternion (es una estructura creada por mi que tiene 4 variables w, x, y, z donde w es la parte real y x,y,z la parte imaginaria)
7. El angulo yaw

Los métodos son:
### Constructor
Crea el objeto y debe pasarsele como parámetro un puntero de tipo TwoWire donde indique que pines se van a usar para la comunicación I2C

`Sensor_Distancia(TwoWire* wireExt);`

### Begin
Inicia el sensor. Esto debe estar en setup() y tiene varios parámetros opcionales:
1. addr: dirección del sensor. Por defecto es 0x68 (según la configuración de pines del sensor puede ser tambíen 0x69)
2. ACCEL_FS_SEL a: escala máxima del acelerometro. Por defecto es 16G
3. GYRO_FS_SEL g: escala máxima del giroscopo. Por defecto 2000 DPS
La llamada es `bool begin(uint8_t addr,ACCEL_FS_SEL a, GYRO_FS_SEL g)` y nos devuelve true si ha podido hacerlo

### Calibrate
Al llamar este método se hace la calibración del sensor

### Update
Actualiza las lecturas del sensor y vuelve a calcular el quaternio y el ángulo YAW (angulo sobre eje Z, es decir, lo que ha girado nuestra aspiradora)

### Metodos GET
Hay métodos para devolver cada lectura del acelerometro, del giroscopo, del magnetómetro, las 4 variables del quaternio y el ángulo YAW

### Metodo To String
Nos devuelve toda la información en forma de texto para imprimirlo. La llamada es: `String toString();`


[Volver a la página general de programación del microporcesador](Programacion_Micro)