_Información extraída de [Last Minute ENGINEERS](https://lastminuteengineers.com/arduino-1602-character-lcd-tutorial/)_

![](https://lastminuteengineers.com/wp-content/uploads/2019/12/Tutorial-Interfacing-16x2-character-LCD-with-Arduino-Uno.jpg)

Este tutorial explica como programar las pantallas LCD de caracteres. No sólamente las de 16x2 (1602) sino cualquier LCD de caracteres (p.ej. 16x4, 16x1, 20x4, etc.) ya que todas se basan en el mismo [chip controlador de Hitachi: el HD44780](https://en.wikipedia.org/wiki/Hitachi_HD44780_LCD_controller)

> ¿Sabías que...?
>
> LCD es la abreviatura de Liquid Crystal Display (Pantalla de Cristal Líquido). Básicamente es una pantalla que usa cristales en estado líquido para producir las imágenes.
>
> Al aplicar corriente en este tipo de cristales, se vuelve opaco bloqueando la luz que hay detras la pantalla. Como resultado esa zona queda más oscura que el resto. De esta manera es como se muestran los caracteres en pantalla.
>

# Resumen del Hardware

Estas pantallas LCDs son ideales para mostrar texto/caracteres únicamente, de ahí su nombre _LCD de caracteres_. La pantalla tiene una luz trasera tipo LED y puede mostrar 32 caracteres ASCII en dos columnas con 16 caracteres por columna.

![](https://lastminuteengineers.com/wp-content/uploads/arduino/16x2-Character-LCD-5x8-Pixel-Matrix-Grid.png)

Si miras de cerca una de estas pantallas podrás ver la zona rectangular correspondiente a cada caracter. Cada uno de los caracteres está formado de diminutos cuadraditos que son pixels que constituyen el caracter. Cada caracter está formado por una rejilla de 5x8 pixels.

Hay una gran variedad de modelos, tamaños y colores: por ejemplo, 16x1, 16x4, 20x4, con texto blanco sobre fondo azul, texto negro sobre fondo verde, etc.

La buena noticia es que todas estas pantallas se usan y programan de la misma forma. El código se deberá ajustar al tamaño de filas/columnas de la pantalla, pero el cableado y resto de programación son idénticos.

# Pinout LCD 16x2 de Caracteres

Antes de adentrarnos en el código de ejemplo, veamos primero como se conectan estas pantallas.

> ATENCIÓN
>
> En esta sección veremos el conexionado y programación de los LCD de 16 pines. La ventaja de estas pantallas es que son muy comunes y el IDE de Arduino ya tiene una librería para programarlos directamente de forma fácil. El inconveniente es que usan muchos pines de nuestra placa, por eso existen alternativas que necesitan menos pines. Una solución es usar un módulo de expansión I2C con  lo que se reduce el conexionado a sólo cuatro cables.
>
> Tratamos como programar los LCDs con estos módulos I2C en el tutorial [Display 16x2 Character LCD - Expansión I2C](Display-16x2-Character-LCD---Expansión-I2C)
>

![](https://lastminuteengineers.com/wp-content/uploads/arduino/16x2-Character-LCD-Display-Pinout.png)

* `GND o VSS` Se conecta al _ground_ de Arduino

* `VCC o VDD` Es la alimentación del LCD y necesita 5V. Puedes conectarlo a la salida de 5V de Arduino

* `Vo (Contraste LCD)` Controla el contraste y brillo del LCD. Usando un simple divisor de tensión con un potenciómetro, podemos ajustar el contraste manualmente.

* `RS (Register Select)` Le dice al microcontrolador que el LCD está enviando comandos o datos. Básicamente este pin se usa para diferenciar si envia un comando o un dato.

* `R/W (Read/Write)` Controla si se está leyendo o escribiendo del/al LCD. En general siempre usaremos el LCD como dispositivo de SALIDA, por tanto pondremos este pin a _LOW_ (GND). De esta manera el LCD siempre estará en modo WRITE (Escritura).

* `E (Enable)` Se utiliza para habilitar el dispositivo. Es decir, si este pin está a _LOW_, el LCD ignora lo que ocurra en R/W, RS y las líneas de datos. Cuando el pin está en _HIGH_, el LCD procesa los datos y señales de entrada.

* `D0-D7 (Bus de Datos)` Transportan los datos de 8 bits que enviamos a la pantalla. Por ejemplo, si queremos ver una 'A' mayúscula pondremos estos pines a 0100 0001 (correspondiente al código ASCII 65, que precisamente es la 'A').

* 'A-K (Ánodo & Cátodo)` Normalmente se usan para controlar la luz trasera del LCD.