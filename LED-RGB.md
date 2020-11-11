_(Información extraída de [DroneBot Workshop](https://dronebotworkshop.com/rgb-leds/))_

<img src="https://ae01.alicdn.com/kf/Hd0a246a02e2f45ada113529981d20df9G/Tira-de-luces-Led-direccionable-individualmente-1-5m-5V-WS2812B-WS2812-RGB-inteligente-tiras-de-p.jpg_Q90.jpg_.webp" width="640"/>

# Introducción

Los LEDs son excelentes como indicadores y _display_ de bajo coste. Consumen poco y son ideales para proyectos alimentados con baterías.

Los LEDs RGB están formados por tres LEDs combinados en un mismo encapsulado. Además de emitir los tres colores primarios RGB (rojo, verde, azul) pueden mostrar potencialmente cualquier color del arco iris combinado diferentes intensidades de cada componente de los tres colores.

Hay diferentse modelos de LEDs RGB, en este artículo veremos dos tipos:

* LED RGB estandard
* LEDs RGB _inteligentes_

Los LEDs estandard pueden usarse directamente, mientras que las tiras de LEDs _inteligentes_ requiren de un microcontrolador. Un Arduino es ideal para ambos tipos.

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/rgb-leds.jpg?w=768&ssl=1)


Antes de realizar los proyectos con LEDs echemos un vistazo a la teoría del color, esto nos ayudará a entender cómo crear multitud de colores a partir de los tres primarios.

# Teoría del Color

La teoría del color estudia la mezcla de colores para obtener diferentes efectos visuales.

Los primeros trabajos alrededor de la teoría del color datan de mediados del 1400 y los primeras investigaciones fueron realizadas por Leonardo da Vinci e Isaac Newton. Fue Newton quien elaboró el concepto de _rueda de color_, un diagrama que describe el uso de "colores coplementarios" que se usa todavía hoy en día.

Estos trabajos iniciales eran muy subjetivos ya que se basaban en la percepción personal, más que en uso de modelos del mundo real.

La teoría del color moderna data de finales del siglo 19 y principios del 20.

##  Mezcla Aditiva vs Substractiva

Hay dos modelos básicos de mezcla de colores - Aditivo y Substractivo.

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/rgb-cmy-primary-colors.jpg?w=768&ssl=1)

Los modelos aditivos usan los colores primarios que se AÑADEN entre ellos para producir el color deseado. El modelo Substractivo funciona al contrario, los colores primarios se substraen uno del otro para conseguir el efecto deseado.

El modelo aditivo se usa en dispositivos que emiten luz, como nuestros LEDs RGB o la pantalla de vídeo en la que probablemente estás leyendo esto ahora. El modelo RGB es el más popular (pero no el único) y usa una mezcla de Rojo, Verde y Azul para crear prácticamente cualquier color.

Uno de los colores que no se pueden crear con el modelo aditivo es el Negro. Por este motivo, las pantallas que usan el esquema RGB se contruyen normalmente sobre un fondo negro, de forma que la ausencia de rojo, verde y azul da como resultado el negro.

Si se combina con igual intensidad rojo, verde y azul da como resultado el blanco. 

Un modelo Substractivo bastante común es el Cyan, Magenta, Yellow (cian, magenta, amarillo) o CMY. El modelo substrativo se usa en medios que absorben luz, como los medios impresos. Si tienes una impresora a color los cartuchos que usa son precisamente de color cyan, magenta y amarillo.

Muchas impresoras usan el modelo CMYK, donde la "K" viene de "key" (clave), y representa el color clave que es el negro.

Los modelos CMY o CMYK no pueden producir blanco, por eso normalmente se usan sobre un medio (papel) blanco de forma que la ausencia de color da precisamente el blanco del papel.

Puesto que los LEDs usan el modelo aditivo nos centraremos en este modelo a lo largo de este artículo.

## Temperatura de Color

Si alguna vez has comoprado luces para casa probablemente habrás oído el término "temperatura del color".

La temperatura del color explica la diferencia de tonalidad entre dos bombillas que son, en principio, blancas ambas, pero que emiten diferente color.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/color-temperature.jpg?w=768&ssl=1)

La temperatura de color se mide en Grados Kelvin.

La bombilla que emite un color blanco cálido de tu comedor o dormitorio suele tener una temperatura de unos 2700 - 3200 grados Kelvin.

Las luces usadas en estudios de video o fotografía suelen ser de unos 5500 - 5600 grados Kelvin, parecida a la temperatura de color de la luz solar.

Cuanta más alta es la temperatura más blanca se percibe la luz, mientras que a menos temperatura más rojiza se percibe.

# LEDs RGB Básicos

Usaremos dos tipos de LEDs RGB en nuestros experimentos.

El primer tipo es lo que llamaremos "básico", el típico LED RGB que viene en un encapsulado como se muestra en la figura:

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcQe0m6tCQHrUhsREPFNPnamW-OC2LtlWQbz3H5wfs2dWU9FAVAAdop1-FJgS5u00pGr1cnox68&usqp=CAc)

El segundo tipo serán los LEDs RGB _direccionables_ o _inteligentes_, también conocidos como "NeoPixel".

# LED RGB de Ánodo & Cátodo común

Los LED RGB básicos están disponibles en dos configuraciones - ánodo común y cátodo común. La configuración describe qué pata de los tres leds internos está conectada entre ellos - la positiva (ánodo común) o la negativa (cátodo común).

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/rgb-common-anode-and-cathode.jpg?w=768&ssl=1)

_(Imagen extraída de [ebotics.com](https://www.ebotics.com/activity/project-no-2-control-a-rgb-led/))_
<img src="https://www.ebotics.com/wp-content/uploads/2018/06/ANOD_CATHOD-624x598.png" width="300"/>

En cualquier caso el LED tendrá cuatro conexiones:

* Conexión Común (Ánodo o Cátodo)
* LED rojo (R)
* LED verde (G)
* LED azul (B)

Típicamente estos LEDs RGB tienen el siguiente pinout:

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/rgb-led-pinout.jpg?w=768&ssl=1)

## Resistencias de protección

No puedes conectar directamente el LED RGB a la fuente de alimentación (o los pines de Arduino) o destruirás rápidamente el LED. Como cualquier otro LED necesitarás proteger cada LED interno de exceso de corriente.

Necesitarás un total de tres resistencias de protección, una por cada LED. No intentes usar sólo una en la pata común.

Como cualquier otro LED, necesitas una serie de parámetros para calcular los valores de estas resistencias:

***
```
+ Voltaje de Alimentación (Vs)  - El voltaje que proviene de la fuente de alimentación
+ LED Forward Drop Voltage (Vf) - El voltaje que pasa por el LED al conectarlo al circuito
+ Máxima corriente del LED (i)  - Cuánta corriente puede soportar el LED
```
***

Los dos últimos parámetros los puedes encontrar en la hoja de especificación del LED.

Siendo estrictos, no deberáis asumir que los tres LEDs internos tienen las mismas especificaciones. Normalmente el _Vf_ de cada LED será diferente.

Una vez encontrados los parámetros de cada LED interno puedes usar la siguiente fórmula para determinar la resistencia de cada uno:

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/led-dropping-resistor-formula.jpg?w=768&ssl=1)

Recuerda que en la fórmula las unidades de corriente son en amperios pero muchos fabricantes de LEDs dan las unidades en miliamperios. Por tanto un valor de 30 miliamperios significa 0.03 amperios.

Como ejemplo el LED usado en el proyecto extraído de [dronebotworkshop.com](https://dronebotworkshop.com/rgb-leds/) tiene las siguientes especificaciones:

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/04/rgb-led-specs.jpg?w=768&ssl=1)

Observa que el LED rojo tiene un _forward voltage drop_ diferente a los otros dos LEDs. Por tanto, para hacerlo bien, deberías usar valores diferentes para cada resistencia de protección.

Veamos cómo calcular la resistencia para el LED rojo. Si ponemos los valores de arriba en la fórmula de Ohm:

![](https://latex.codecogs.com/svg.latex?\dpi{400}%20R=%20\frac{5V-2V}{\0.03A}%20=%20\frac{3V}{\0.03A}%20=%20100%20%20\Omega)

Siguiendo el mismo procedimiento obtenemos los valores de resistencias:

* Rojo - 100 Ohms
* Verde y Azul - 50 Ohms

100 Ohms es un valor estandard de resistencia, pero 50 Ohms no. Puedes usar 47 Ohm o 56 que sí son valores estandard.


Ten en cuenta que con estos valores la intensidad que circula por los LEDs será la máxima permitida y se deteriorarán antes. Además, la mayoría de microcontroldores no son capaces de proporcionar estos valores de intensidad y puedes dañar la placa. 

Es recomendable siempre trabajar con intensidades menores a las máximas.

# LEDs RGB con Arduino

Ahora es el momento de conectar los LEDs y realizar algunas pruebas.

En este experimento usaremos Arduino para ajustar las intensidades de los LEDs rojo, verde y azul. Esto nos permitirá realizar combinaciones de cualquier color que queramos (excepto negro).

Para controlar los niveles usaremos tres potenciómetros, cualquier tipo sirve, siempre que el valor sea de al menos 10k.

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/Control%20LED%20RGB%20Con%20Pot.PNG)


Usaremos resistencias de 220 ohm para los tres LEDs internos, aunque puedes ajustar los valores y usar valores diferentes para cada LED. Esto permitiría un control más preciso de las intensidades de cada LED. Busca las especificaciones de tu LED (probablemente encontrarás una en Internet) y aplica la fórmula mostrada anteriormente.

Usaremos PWM para controlar la intensidad de los LEDs. Si necesitas un repaso de cómo funciona PWM echa un vistazo al artículo "[Control de Motores DC con el Módulo L298N](Control-de-Motores-DC-con-el-M%C3%B3dulo-L298N)". En este artículo se usaba PWM para regular la velocidad de los motores DC pero sigue siendo válido para controlar el brillo de los LEDs.

# Programa Arduino

Una vez está todo conectado habrá que cargar algún programa. Este es el _sketch_ que usaremos:

```C++
/*
  Demostración LED RGB

  RGB-led-pot-demo.ino

  Control de un LED RGB usando tres potenciómetros.

  Código original de dronebotworkshop.com
  Modificado y adaptado por:
  PensActius 2020
  http://www.pensactius.cat

*/

// Constantes para los pines del LED
const int LED_RED = 11;
const int LED_GREEN = 10;
const int LED_BLUE = 9;

// Definición de los pines para los potenciómetros
const int POT_RED = A0;
const int POT_GREEN = A1;
const int POT_BLUE = A2;

// Variables para los valores de potenciómetros e intesidad de cada LED
int redValue;
int greenValue;
int blueValue;

//---------------------------------------------------------------------------
// setup()
//---------------------------------------------------------------------------
void setup() 
{
  // Los pines del LED son SALIDAS
  pinMode (LED_RED, OUTPUT);
  pinMode (LED_GREEN, OUTPUT);
  pinMode (LED_BLUE, OUTPUT);

  // En placas Arduino UNO no es necesario especificar las entradas analógicas
  // A0,A1,etc. porque únicamente funcionan como entradas.

  // Configura puerto Serie
  Serial.begin (9600);
}

//---------------------------------------------------------------------------
// loop()
//---------------------------------------------------------------------------
void loop() 
{
  // Lee los valores de los potenciómetros
  redValue = analogRead (POT_RED);
  greenValue = analogRead (POT_GREEN);
  blueValue = analogRead (POT_BLUE);

  // Convierte los valores a rango de 0-255
  redValue = map (redValue, 0, 1023, 0, 255);
  greenValue = map (redValue, 0, 1023, 0, 255);
  blueValue = map (blueValue, 0, 1023, 0, 255);

  // Utiliza los valores calculados para establecer el color del LED RGB
  setColor (redValue, greenValue, blueValue);

  // Muestra los valores de color por el monitor serie
  Serial.print("Red: ");
  Serial.print(redValue);
  Serial.print(" - Green: ");
  Serial.print(greenValue);
  Serial.print(" - Blue: ");
  Serial.println(blueValue);
}

//---------------------------------------------------------------------------
// setColor()
//---------------------------------------------------------------------------
void setcolor (int redValue, int greenValue, int blueValue) 
{
  analogWrite (LED_RED, redValue);
  analogWrite (LED_GREEN, greenValue);
  analogWrite (LED_BLUE, blueValue);
}
```
Comenzamos definiendo una serie de constantes para hacer más legible el código. En primer lugar definimos los pines que se usan para conectar el LED RGB. Los tres pines que controlan cada LED interno del RGB han de soportar PWM. Si usas una placa diferente a Arduino deberás buscar qué pines soportan esta característica.

A continuación definimos trs constantes más para los pines de las tres entradas analógicas usadas por los potenciómetros.

Usamos tres variables de tipo entero para almacenar los valores rojo, verde, azul que pasaremos a los LEDs (también usado de forma temporal para leer los valores de los potenciómetros).

En la función `setup()` definimos los pines del LED RGB como salidas. También inicializamos el monitor serie para poder mostrar los valores RGB por pantalla. Fíjate que no es necesario definir los pines analógicos (A1, A2, etc.) como entradas ya que éstos únicamente pueden funcionar como entrada, y por tanto no hay ambigüidad a la hora de usarlos.

Antes de comentar la función _loop_ veamos la función `setColor()`. Esta es una función propia - la hemos creado nosotros - para establecer el color del LED RGB. 

La función acepta tres entradas - en terminología informática se dice que acepta tres parámetros - una para cada color. Utilizando la función de [Arduino analogWrite](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/) producimos la señal PWM por el pin correspondiente.

Ahora que ya entendemos la función _setColor_ ya podemos volver al _loop_.

Comenzamos la función `loop()` leyendo los valores de los tres potenciómetros usando la función de [Arduino analogRead](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/). Esta función produce un rango de valores que depende de la placa. En Arduino Uno y similares (Arduino Nano, Pro mini, etc.) el rango de valores va de `0` a `1023`, ya que el microcontrolador que llevan - _Atmel 328P_ - tiene un ADC (Analog Digital Converter - Conversor Digital Analógico) de 10 bits de resolución.

Necesitamos convertir este valor para mantenerlo a un rango entre 0 y 255 para la intensidad de cada componente RGB. Para eso usamos la función [Arduino map](https://www.arduino.cc/reference/en/language/functions/math/map/).

Una vez realizada la conversión simplemente pasamos los valores a la función que vimos anteriormente, _setColor_.

Finalmente escribimos los valores al monitor serie.


Controlar un LED RGB es bastante sencillo. Pero cómo hacer para controlar multitud de LEDs RGB?

Si quieres controlar muchos LEDs RGB, como una tira de LEDs RGB (no direccionable), podrías usar tres transistores y una fuente externa de alimentación con el _sketch_ que acabamos de ver. Los transistores son `imprescindibles` ya que las salidas de Arduino (y cualquier placa) son incapaces de proporcionar tanta corriente.

Por supuesto esto permitirá controlar tantos LEDs RGB como los transistores y fuentes de alimentación sean capaces de soportar, siempre y cuando lo que quieras es encenderlos todos del mismo color.

Pero ¿y si lo que quieres es controlar múltiples LEDs RGB de manera independiente? Para eso necesitas un tipo de tira de LEDs RGB diferente.

# Tira de LEDs RGB Direccionable

Hay otro tipo de tira de LEDs RGB muy popular, la llamada tira de LEDs RGB "direccionable" o "inteligente". Es posible que las hayas visto con el nombre "NeoPixels" que en realidad no es maś que el nombre que la compañía Adafruit ha dado a su línea de LEDs RGB direccionables.

Estos LEDs direccionables usan un circuito integrado llamado WS2812 que se encarga de controlar los LEDs RGB. Los LEDs tienen este chip integrado en el mismo encapsulado.

_(Imágen extraída de [howtomechatronics.com](https://howtomechatronics.com/tutorials/arduino/how-to-control-ws2812b-individually-addressable-leds-using-arduino/))_

![](https://howtomechatronics.com/wp-content/uploads/2018/01/WS2812B-LED-Driver-IC-5050-RGB-LED-768x432.jpg)

Cada LED RGB WS2812 tiene cuatro conexiones, igual que un LED RGB convencional. Pero a diferencia de un LED convencional no exponen los elementos RGB de forma directa, sino de la siguiente forma:

* `Data In` - Entrada bien desde el microcontrolador o desde el LED anterior en la cadena

* `5-Volts` - La alimentación de la tira. No es necesario resistencia de protección, ya que cada LED tiene la suya propia interna.

* `Ground` - La conexión a Ground (tierra).

* `Data Out` - Salida que se conecta al siguiente LED de la cadena.

![](https://microcontrollerslab.com/wp-content/uploads/2020/02/NeoPixel-LEDs-with-WS812.jpg)

Estas tiras se pueden controlar usando sólo un pin de la placa Arduino. Cada LED tiene en la tira tres conectores a cada lado, dos para alimentación y uno para datos. La **flecha indica el sentido** del flujo de datos. La salida de datos _Data Out_ del LED anterior está conectado con el _Data In_ del LED siguiente. Se puede cortar la tira al tamaño deseado, manteniendo (soldando cables) estas conexiones.

_(Información extraída de [howtomechatronics.com](https://howtomechatronics.com/tutorials/arduino/how-to-control-ws2812b-individually-addressable-leds-using-arduino/))_
## Alimentación de una Tira de LEDs RGB

En cuanto a alimentación usan 5V para cada LED Rojo, Verde y Azul y gasta unos 20mA cada uno. Esto significa un total de 60mA por cada LED a máximo brillo. En un uso real, no obstante, es raro que los LEDs usen el máximo de intensidad. Cuando se mezclan colores y realizan animaciones la corriente consumida será bastante inferior. Aunque es imposible estimar el consumo absoluto para todos los casos, en general se puede considerar que de media consumen unos 20mA/LED.

Para estimar la alimentación necesaria, multiplica el número de LEDs por 20 (o 60 si quieres mantener un margen de seguridad estricto), y luego divide por 1000. Por ejemplo:

`60 NeoPixels x 20 mA / 1000 = 1.2 Amps mínimo`

`60 NeoPixels x 60 mA / 1000 = 3.6 Amps mínimo`

Ten en cuenta que cuando se alimenta Arduino desde el USB del ordenador, el pin `5V` puede proporcionar como mucho unos `400mA`, y si se alimenta por el conector de _barril_ externo unos 900mA. 

Esto significa que si usas varios LEDs y la cantidad de corriente necesaria supera los valores mencionados anteriormente, **deberás usar una fuente externa de 5V**. En este caso deberás conectar los dos `Ground` entre sí (lo que se conoce como conectarlas en _Ground Común_)

![](https://cdn-learn.adafruit.com/assets/assets/000/030/892/large1024/leds_Wiring-Diagram.png?1456961114)

## Recomendaciones de Buenas prácticas 
_(Extraído de [learn.adafruit.com](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices))_

* Si se alimenta la tira con una fuente de alimentación externa, añade un condensador de unos 1000uF entre los terminales + y -. El condensador almacena los cambios repentinos de corriente consumidos por la tira.

* Pon una resistencia entre 300 y 500 Ohm entre el pin de salida del microcontrolador y la entrada del primer LED de la tira. La resistencia debería estar al final del cable, lo más próximo posible a la tira de LEDs, no al microcontrolador. _Algunas tiras ya llevan incorporada esta resistencia; ante la duda, añádela, no hay problema por duplicarla_. Esta resistencia no es necesaria si no se usa alimentación externa.

* Las tiras de LEDs que se alimentan a 5V **requieren** una señal a 5V. Si se usa un microcontrolador a 3.3V (como ESP8266/32 o Raspberry) puede que la señal 3.3V no sea lo suficientemente "alta" como para que lo detecte como un '1' el chip de la tira. El chip WS2812 recomienda un mínimo del 70% de la alimentación de la tira.

Hay dos posibles soluciones a este problema:

* Reducir el voltaje de alimentación de la tira NeoPixels a un voltaje próximo (o igual) al del microcontrolador. Por ejemplo, podrías alimentar la tira a 3.3V en lugar de a 5V.

* Usar un [level shifter](https://www.adafruit.com/product/1787) (o también [este otro](https://es.aliexpress.com/item/32848959234.html?spm=a2g0o.productlist.0.0.441e35e0KZzIgb&algo_pvid=d835fb83-f6e8-472c-9a7b-00cd22012aa5&algo_expid=d835fb83-f6e8-472c-9a7b-00cd22012aa5-12&btsid=0b0a555916050790299427559ecc59&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)) para _subir_ la señal del microcontrolador de 3.3V a 5V.

# Programación con Arduino

Hay a fecha de hoy un par de librerías muy comunes para controlar las tiras RGB direccionables:

* La librería Adafruit NeoPixel - Sencilla para comenzar, pero para hacer transiciones de colores se compilca un poco el código.

* La librería FastLED - Esta librería está ganando terreno por ser más eficiente y facilitar la programación de transiciones de colores. Es la librería que usaremos en este artículo.

## Instalación FastLED

La libería FastLED puede instalarse directamente desde el _Gestor de Librerías_ de Arduino.

* Abre el IDE Arduino. Asegúrate de usar la versión 1.8 o superior.
* Haz clic en el menú _Programa_ en la barra superior del menú.
* Haz clic en el submenú _Incluir Librería / Administrar Bibliotecas_. Se abrirá el cuadro de diálogo _Gestor de Librerías_.
* En el cuadro de texto _Filtre su búsqueda_ introduce el texto `fastled`.
* Encontrarás la librería _FastLED by Daniel García_. A fecha de estas líneas la última versión es la 3.3.3. Haz clic en `Instalar`.
* Cuando termine de instalarse haz clic en el botón Cerrar.

# Ejemplo 1 - Uso básico

EVamos a comenzar por ver cómo se usa de forma básica la librería para encender LEDs. Después ya pasaremos a ver algunos efectos. Usaremos sólamente 10 LEDs para mantenernos en márgenes seguros y poder conectarlo de forma sencilla directamente alimentado desde el pin `5V` de Arduino.

```C++
/*
  Demostración LED RGB

  FastLED-basico.ino

  Uso básico de la librería FastLED para encender LEDs de forma secuencial.

  Código original de dronebotworkshop.com
  Modificado y adaptado por:
  PensActius 2020
  http://www.pensactius.cat

*/

// Incluye la librería necesaria FastLED
#include <FastLED.h>

// Pin al que está conectado la tira
const int LED_PIN = 7;
// Número de LEDs a controlar
const int NUM_LEDS = 8;

// Variable de tipo array de CRGB que almacenará las tres intensidades RGB
// de cada LED.
CRGB leds[NUM_LEDS];

void setup()
{
  // Inicializa la librería asociando el array con la tira física según
  // el modelo de chip a usar. En este caso, el chip WS2812.
  FastLED.addLeds<WS2812, LED_PIN, GRB>(leds, NUM_LEDS);
}

void loop()
{
  // Asigna un color a cada LED y lo muestra de forma secuencial, con una
  // pequeña pausa para ver el efecto de encendido progresivo.
  leds[0] = CRGB(255, 0, 0);
  FastLED.show();
  delay(500);

  leds[1] = CRGB(0, 255, 0);
  FastLED.show();
  delay(500);

  leds[2] = CRGB(0, 0, 255);
  FastLED.show();
  delay(500);

  leds[3] = CRGB(0, 128, 128);
  FastLED.show();
  delay(500);

  leds[4] = CRGB(128, 128, 0);
  FastLED.show();
  delay(500);

  leds[5] = CRGB(128, 0, 128);
  FastLED.show();
  delay(500);

  leds[6] = CRGB(0, 255, 128);
  FastLED.show();
  delay(500);

  leds[7] = CRGB(128, 128, 128);
  FastLED.show();
  delay(500);
}
```