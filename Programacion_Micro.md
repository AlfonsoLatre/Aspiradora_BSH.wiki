# PROGRAMACIÓN DEL MICROPROCESADOR
La programación del proyecto se dividió en módulos (dentro de la carpeta lib) para poder hacerlo más cómodo de corregir y cambiar. Estos módulos son:
1. [Pantalla TFT](Pantalla_TFT): en este módulo se encuentran las funciones para controlar la pantalla TFT ST7789 2". 
2. [Sensor Distancia](Sensor_Distancia): en este módulo se encuentran las funciones para controlar el sensor de distancia VL6180.
3. [Sensor Inercial](Sensor_Inercial): en este módulo se encuentran las funciones para controlar el sensor inercial (magnetometro, giroscopo y acelerómetro) MPU9250
4. [Casillero](Casillero): en este módulo están las funciones para crear y editar la cuadrícula que se hace de la casa y por los puntos por los que se pasa
5. [Hour](Hour): en este módulo se encuentran los objetos de tipo hora (horas-minutos-segundos) y las funciones para editarlas
6. [SoC](SoC): aquí nos encontramos con las funciones para controlar el nivel de carga de la batería
7. Servidor: en este módulo se encuentra la comunicación via Wifi con un servidor. Sin embargo, por problemas con el micro no se pudo utilizar por lo que se hizo el siguiente módulo. (Debido a que no se utiliza no se ve necesario la implementación de una Wiki para el mismo)
8. [Comunicación Via USB](Comunicacion_USB): módulo con la comunicación via serial con el ordenador para enviar la información.

Todos estos módulos (excepto servidor) fueron utilizados en el archivo main. En este se encuentra el código que se ejecuta como tal. Ahora se va a proceder a explicarlo:

## LIBRERÍAS
En este archivo se deben incluir todos los módulos creados por nosotros y además la librería estandar de Arduino.h
```
#include <Arduino.h>
// OWN CLASSES
#include <Casillero.h>
#include <Hour.h>
#include <Sensor_Inercial.h>
#include <SoC.h>
#include <USB_Comunication.h>
#include <Pantalla_TFT.h>
```

## DEFINICIONES
Para facilitar la comprensión de las lineas de código se definieron varias constantes. En un primer grupo, se definen las constantes genéricas como las velocidades de las comunicaciones, circunferencia de la rueda, tiempo en espera antes de enviar los datos, etc. Tras esto se definen las cosas necesarias para el control de batería (tipo carga y fuente y los consumos de cada elemento). Por último, se definen los pines que se utilizan.

## ESTADOS
El funcionamiento del main se va a hacer con una máquina de estados donde existen 4 posibilidades:
1. La aspiradora está apagada (OFF)
2. La aspiradora está encendida (ON)
3. La aspiradora está en Stand-By. Esto sucede cuando se ha "apagado" y aun no ha pasado el tiempo de espera para enviar datos (STANDBY)
4. La aspiradora envia los datos (SEND_INFO)

## VARIABLES
La siguiente parte del código es la declaración de variables. Estas empiezan con unas flags las cuales se utilizarán en interrupciones (para agilizar el código). Tras esto, se declaran los objetos y las variables auxiliares

## FUNCIONES
Como funciones dentro del main solo están las interrupciones y la función para enviar la información al servidor. 
En cuanto a las interrupciones, unicamente activan un flag (por si saltan varias seguidas que no se bloqueen entre ellas) y son las siguientes:
1. ButtonInterrupt(): cuando se aprieta el boton de ON/OFF
2. Hall1Interrupt(): cuando se detecta el primer sensor Hall
3. Hall2Interrupt(): cuando se detecta el segundo sensor Hall
4. oneSec(): interrupción periodica cada 1 segundo para llevar una cuenta del tiempo transcurrido

## SET-UP
En el set-up se activan los puertos (entradas y salidas), interrupciones (tanot hardware como un timer de 1 segundos) y se inician los objetos

## LOOP
Se implementa la máquina de estados vista en los entregables. 

[Volver a la pagina principal del proyecto](Home)