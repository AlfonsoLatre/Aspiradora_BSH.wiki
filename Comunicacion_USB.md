# COMUNICACIÓN VIA USB
Debido a los problemas de picos de corriente del microcontrolador se ha optado a realizar una comunicación serie via usb para enviar los datos al servidor. Para ello se ha creado una clase que se encarga de esa comunicación.
La comunicación no se hace unicamente enviado los datos crudos sino que para que se pueda interpretar correctamente en el ordenador (archivo python) se añade un HEADER, un FOOTER y un CRC (paridad). El HEADER es 0xAA y el FOOTER 0x55. En cuanto a la paridad se calcula con puertas XOR entre los bytes. 

Una vez que el ordenador recibe la información es enviada a un servidor (PHP+Mysql). Para asociar varios mensajes (uno para cada dato enviado) a la misma entrada en el servidor, primero se debe solicitar un identificador único y luego ese identificador se pasa en cada mensaje enviado. Además, para que el servidor sepa como tratar el dato (no es lo mismo solicitar este identificador que subir las horas o la matriz) se envia antes del mensaje (y el identificador) un byte indicando la instrucción. Existen 4 tipos:
1. 0x3A: sirve para solicitar el identificador 
2. 0x3B: sirve para enviar los ultrasónicos
3. 0x3C: sirve para enviar las horas
4. 0x3D: sirve para enviar las celdas

En esta clase hay varios parámetros pero son internos del sistema y el usuario no puede acceder a ellos. Estos parámetros son:
1. bufferRead: el mensaje que se recibe como respuesta del servidor
2. lengthRead: longitud del mensaje recibido como respuesta
3. serialPort: puerto por el que se envia (normalmente es Serial)
4. session_id: es el identificador único de esta sesión. (Al crear una nueva se borra automaticamente)
5. lengthSessionId: longitud del identficador de la sesión

Además existen varios métodos privados y públicos:

### WRITE
Enviar un mensaje al ordenador. A este método hay que pasarle un puntero del mensaje en bruto y la longitud del mismo. Este se encarga de añadir el HEADER, FOOTER y el CHECKSUM de forma opaca para el usuario.
Además, este método es privado, es decir, no se puede llamar desde el archivo main.

### READ
Este método permite leer un mensaje enviado desde el ordenador e interpretarlo (quitar el HEADER y FOOTER y comprobar si el mensaje ha llegado bien con el checksum). Devuelve true si ha podido leer correctamente el mensaje y false si no. Este método es privado, es decir, no se puede llamar desde el archivo main.

### GET MESSAGE
Este método nos devuelve la respuesta enviada desde el ordenador. Este método es privado, es decir, no se puede llamar desde el archivo main.

### GET MESSAGE LENGTH
Este métdoo nos devuelve la longitud de la respuesta enviada desde el ordenador. Este método es privado, es decir, no se puede llamar desde el archivo main.

### Constructor
Sirve para crear un objeto de tipo comunicación usb. La llamada es: `USB_Comunication(HardwareSerial* serialPort);` y el serialPort suele ser Serial.

### BEGIN
Inicia el puerto serie con el buadrate correspondiente. Si no se indica nada se considera 115200. La llamdada es: `void begin(uint32_t baudrate);`

### CREATE SESSION
Sirve para crear una sesión para enviar datos al servidor. Al hacer la llamada, el servidor devuelve un session_id que se guarda en los parámetros del objeto. La llamada al método se hace con: `bool createSession();`

### DELETE SESSION
Cierra la sesión (borra el session_id y su longitud). La llamada es: `void deleteSession();`

### SEND ULTRASONIC
Envia el valor del ultrasónico inicial y final de la limpieza. Como parámetros es necesario pasarle ambos valores (la distancia como un float): `bool sendUS(float initUS, float endUS);`

### SEND HOURS
Este método envia la hora de inicio y final de la limpieza. Se pasan como parámetros dos objetos horas y el código se encarga de enviarlo para poder visualizarlo en el servidor como una hora (hh::mm:ss). La llamada es: `bool sendHours(Hour initHour, Hour endHour);` y devuelve true cuando lo ha podido hacer. 

### SEND MATRIX
Este método envia el mapeo de la casa para poder ser interpretada en el servidor. Se le debe pasar un puntero del objeto Casillero. `bool sendMatrix(Casillero* matrix);`. Al igual que los dos anteriores, devuelve true cuando ha podido enviarla correctamente


[Volver a la página general de programación del microporcesador](Programacion_Micro)