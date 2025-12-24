# PANTALLA TFT
Dentro de esta clase hay dos parámetros que son la "pantalla" como tal (un objeto Adafruit_ST7789) y el color de fondo que se desea poner.
En cuanto a los métodos tenemos los siguientes:
### Constructor
Este método crea un objeto de tipo Pantalla_TFT. Esta pantalla funciona via SPI. Por tanto, es necesario pasarle todos los pines que van a usarse (MOSI_PIN y SCLK_PIN no son obligatorios ponerlos. En caso de no hacerlo se ponen automaticamente en los Hardware).

`Pantalla_TFT(int CS_PIN,int DC_PIN,int RST_PIN,int MOSI_PIN,int SCLK_PIN);`

La llamada al constructor se hace en la declaración de las variables (antes de las funciones setup() y loop() del archivo principal)

### Begin
Este método debe llamarse dentro del setup() e inicia la comunicación con la pantalla. Tiene varios parámetros opcionales que son:
1. Ancho de la pantalla. De fábrica puesto en 240
2. Alto de la pantalla. De fábrica puesto en 320
3. Color de fondo. De fábrica puesto en negro
4. Velocidad del SPI. De fábrica puesto en 10MHz

La llamada es la siguiente: `void begin(int width, int height, int color, int SPI_SPEED)`

### Set Cursor
Sirve para posicionar el cursor (donde se va a escribir) en un punto en particular de la pantalla. La llamada a la función se puede hacer tanto en el setup() como en el loop() y tiene la siguiente forma: `void setCursor(int x, int y);`

### Set Text Size
Sirve para indicar el tamaño de la letra de lo que se va a escribir a partir de ahora (lo de antes no cambia) y se indica en px. Al igual que setCursor() se puede llamar en cualquier parte y es: `void setTextSize(int size);`

### Set Text Color
Sirve para indicar el color de la letra (a partir de su llamada). La llamada es: `void setTextColor(int color);` 

### Print & Println
Son dos funciones para escribir en pantalla. La diferencia es que la primera escribe el texto y luego sigue en la misma linea y que Println hace un salto de linea al acabar de escribir. Sus llamadas son:
```
void print(String txt);
void println(String txt);
```

### Clear Screen
Sirve para borrar todo el texto (o dibujos) de la pantalla dejandola entera del color de fondo. La llamada es: `void clearScreen();`


[Volver a la página general de programación del microporcesador](Programacion_Micro)