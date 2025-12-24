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
### READ
### GET MESSAGE
### GET MESSAGE LENGTH
### Constructor
### BEGIN
### CREATE SESSION
### DELETE SESSION
### SEND ULTRASONIC
### SEND HOURS
### SEND MATRIX

[Volver a la página general de programación del microporcesador](Programacion_Micro)