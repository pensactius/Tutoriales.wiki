![](https://alselectro.files.wordpress.com/2016/05/i2clcd.png)

> Este tutorial está pensado para pantallas LCD de caracteres con el módulo de expansión I2C. Si tu LCD no tiene este módulo (tiene 16 pines) consulta el tutorial
>
> * [LCD 16x2 Caracteres](../Display-16x2-Character-LCD)
>

Como se comentó en el tutorial _[LCD 16x2 Caracteres](../Display-16x2-Character-LCD)_, incluso con el modo de 4-bits, hay que usar 6 o hasta 7 pines de Arduino. En una placa como Arduino UNO que tiene sólo 14 E/S (Entrada/Salida) digitales, estamos hablando de casi la mitad sólo para el LCD.

Otra opción sería usar un adaptador I2C que se suelda al LCD (algunos LCDs ya vienen con el adaptador soldado). De esta manera sólo se usan dos pines para E/S.

# El bus I2C

I2C -también llamado IIC- son las siglas de Inter Integrated Circuit bus  (Circuito Inter Integrado). Fue desarrollado por Philips Semiconductors en 1982 para las televisiones. La idea era que los circuitos integrados en las televisiones pudieran "hablarse" los unos a los otros usando un bus estandard.

Este bus ha ido evolucionando y ahora se usa para comunicación entre microcontroladores, circuitos integrados, sensores y micro computadores. Se puede usar para comunicar Arduinos o diferentes micros entre sí, como interfaz entre diversos sensores y dispositivos de salida.

El bus I2C utiliza sólo cuatro conexiones, dos de ellas son para alimentación:

* **Alimentación** - Puede ser 5 voltios o 3.3 voltios, dependiendo de la aplicación. Ten en cuenta que hay que tener precaución si se está trabajando con dispositivos I2C que funcionan a 3.3V y 5V en el mismo bus.
* **Ground** - Conexión a tierra
* **SDA** - Serial Data. Esta línea se ua para transmitir y recibir.
* **SCL** - Serial Clock. Por aquí se recibe la señal de reloj para tareas de sincronización. Proviene del dispositivo Bus Master.

En comunicaciones I2C existe el concepto de dispositivos Master (Maestro) y Slave (Esclavo). Puede haber varios de cada uno, pero sólo puede haber un Master en un momento dado. En general el microcontrolador (Arduino, ESPxx, STM32, etc.) hará las tareas de Master durante toda la ejecución del programa y el resto de dispositivos I2C conectados harán de Slave.

El Master transmite la señal de reloj que determina lo rápido que se transmitirán los datos por el bus. Hay varias velocidades según el bus I2C. El diseño original de I2C usaba relojes de 100 KHz y 400 KHz. En algunas configuraciones se consiguen velocidades de hasta 3.4 MHz.

Para la mayoría de diseños con Arduino (o placas similares) se usa una frecuencia de 400 KHz.

Cada dispositivo I2C tiene una dirección única que lo identifica del resto de dispositivos conectados al mismo bus. Cuando un Master quiere comunicarse con un dispositivo Slave utiliza la dirección del Slave para iniciar la comunicación. De esta forma podemos tener múltiples dispositivos I2C conectados en un mismo bus sin interferir entre ellos (siempre y cuando tengas dirección I2C diferentes)

# Adaptador I2C

![](https://lh3.googleusercontent.com/proxy/pWd0TyhkgPmCXuBHduUgBhij1aZqRxBP9gmiJlehd5hy4b40tcKOBITGZTwySLo-a2zbfXgHoJsXM7loGLqCeXgM5H-T4Y7h8jymLEEIr09FsqmM5MCP_jjnkcBi54DJ8Sbs621yn51_eXDVJUvwOh0)

El adaptador I2C para el LCD es una pequeña placa soldada a 16 pines macho. La mayoría de estas placas se basan el el chip PCF8574T. Si realizas [una búsqueda en Aliexpress](https://es.aliexpress.com/wholesale?catId=0&initiative_id=SB_20201101013508&isPremium=y&SearchText=pcf8574T+lcd) con las palabras `pcf8574T lcd` encontrarás una gran variedad de estos módulos y LCDs con el módulo ya incorporado. La idea es conectar (soldar) estos pines directamente a los 16 pines del LCD.

El dispositivo tiene además un conector de cuatro pines para el bus I2C. Hay también un potenciómetro pequeño en la placa que permite controlar el brillo de la pantalla del LCD.

La mayoría de estos dispositivos tienen tres _jumpers_ (puentes) o _pads_ para establecer la dirección I2C. De esta forma se puede cambiar la dirección si hay varios dispositivos en conflicto conectados al mismo bus I2C.

