(_extraído de [Python for Undergraduate Engineers](https://pythonforundergradengineers.com/what-is-micropython.html)_)

# Qué es MicroPython 

MicroPython es una versión de Python diseñada para ejecutarse en microcontroladores de bajo consumo. Normalmente Python se ejecuta en un ordenador de mesa o portátil (o también en grandes servidores). En comparación con un ordenador de mesa o portátil un microcontrolador es mucho más pequeño, barato y menos potente. Una versión "normal" de Python no podría ejecutarse en un microcontrolador, ya que Python de por sí requiere de más potencia, memoria RAM y disco duro de las que un microcontrolador puede ofrecer.

Para que MicroPython pueda ejecutarse en una placa de características tan limitadas como el ESP8266, MicroPython contiene únicamente un subconjunto de las funcionalidades de una versión completa de Python. Esto permite que MicroPython sea muy compacto (alrededor de unos 600 KB para la versión de ESP8266) y usa muy poca memoria (tan sólo unos 16 KB según la página principal de MicroPython.

Incluso existe la opción de probar Micopython de forma online con [este simulador online de MicroPython](https://MicroPython.org/unicorn/). El emulador permite ejecutar comandos en un entorno MicroPython y ver los resultados en una placa pyboard virtual.

# ¿Qué se puede hacer con MicroPython?

MicroPython se puede instalar en microcontroladores baratos como el ESP8266. Todo lo que puede hacer el microcontrolador lo puede hacer MicroPython también. Por ejemplo usar el microcontrolador como sensor remoto para medir temperatura, humedad o intensidad de luz.
MicroPython puede usarse también para hacer parpadear los LEDs, controlar matrices de LEDs, o controlar pequeñas pantallas. MicroPython puede controlar motores servo, motores paso a paso y selenoides. También se puede usar para monitorizar niveles de agua, controlar robots o controlar los niveles de voltaje en sistemas embebidos.

# ¿Por qué aprender MicroPython?

Python es un lenguaje de programación muy potente pero a la vez muy sencillo de aprender. Es muy común usar Python para resolver problemas de ingenería como cálculos, estadística, modelado y visualización. Pero Python de por sí es muy limitado a la hora de controlar dispositivos externos al ordenador en que se está ejecutando. Además no sería práctico dejar un portátil al aire libre para medir la temperatura o niveles de agua; pero sí podrías dejar un pequeño y barato microcontrolador junto a un sensor de temperatura o de niveles de agua. Un pequeño robot no podría transportar un pesado portátil, pero un pequeño, ligero y barato microcontrolador de bajo consumo podría controlar un simple robot. No querrías usar un portátil para controlar cada pequeño proyecto electrónico que necesites realizar, pero sí podrías usar un módulo con conexión WiFi que cuesta tan sólo 2€.

(_información extraída de [la documentación oficial de MicroPython](https://docs.micropython.org/en/latest/esp8266/tutorial/intro.html#intro)_)

# Instalación de MicroPython en ESP8266

En esta sección veremos como instalar MicroPython en una placa basada en el chip ESP8266.

## Requerimientos

Lo primero que necesitarás, obviamente, es una placa basada en el chip ESP8266. MicroPython soporta el chip ESP8266 en general, así que cualquier placa con ese chip (como la [Wemos D1 mini](https://es.aliexpress.com/item/32651747570.html?spm=a2g0o.productlist.0.0.c77d389cluQc5v&algo_pvid=b1ab46b7-5b04-4a37-a1aa-eb10d0f8852d&algo_expid=b1ab46b7-5b04-4a37-a1aa-eb10d0f8852d-0&btsid=0bb0623016036225602113486e497f&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) o la [NodeMCU](https://es.aliexpress.com/item/32647690484.html?spm=a2g0o.productlist.0.0.579877f9Dei47n&algo_pvid=32ad6f9d-35df-4dff-8d65-8ef3e991055d&algo_expid=32ad6f9d-35df-4dff-8d65-8ef3e991055d-0&btsid=0bb0624016036228241431590e0af6&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)) debería servir. La característica principal de la placa es cuánta flash tiene, cómo están conectados los pines GPIO (General Purpose Input Output/Entrada Salida de Propósito General) al mundo exterior y si tiene conversor USB-Serie integrado para poder programar directamente desde el USB del ordenador.

El tamaño mínimo de memoria flash es de 1 MByte. Hay una versión especial de MicroPython para placas con 512KB, pero está severamente limitado y hay algunas características eliminadas. No es recomendable esta versión de 512KB para comenzar.

En este tutorial nombraremos los pines usando los nombres del chip (i.e. GPIO0) y no el nombre en la placa. No Debería ser difícil encontrar qué pin corresponde a tu placa en particular.

Como ya se vio en la [Introducción](), yo uso una [versión de NodeMCU algo diferente](https://es.aliexpress.com/item/32961770187.html?spm=a2g0o.productlist.0.0.4ce04083dt2qtX&algo_pvid=be0668b3-9745-446a-8c7e-6ae607acd3b6&algo_expid=be0668b3-9745-446a-8c7e-6ae607acd3b6-16&btsid=0bb0623216036226112982363eb8b5&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_), pero tiene exactamente las mismas funcionalidades que el resto de placas tipo NodeMCU.

Recuerdo el pinout de esta placa:

![NodeMCU pinout](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/05/ESP8266-NodeMCU-kit-12-E-pinout-gpio-pin.png?w=817&ssl=1)

## Obtener el firmware

Lo primero que se necesita es descargar el fichero .bin correspondiente al firmware más reciente de MicroPython. Puedes descargarlo desde la [página de descargas de MicroPython](http://micropython.org/download/esp8266/).

Yo usaré la última versión estable a fecha de escribir estas líneas
* [esp8266-20200911-v1.13.bin](http://micropython.org/resources/firmware/esp8266-20200911-v1.13.bin)

## Cargar el firmware

Una vez descargado el fichero del firmware hay que cargarlo al dispositivo ESP8266. Hay dos pasos involucrados en este proceso: primero hay que poner el dispositivo en modo _boot-loader_ y segundo deberás copiar el firmware a la placa. Los pasos concretos para realizar estos dos pasos dependen de la placa a usar y deberás consultar la documentación de esta para los detalles. 

Si tienes una placa con conector USB y conversor USB-serie integrado, con los pines DTR y RTS cableados de una forma determinada, entonces cargar el firmware debería ser tarea fácil, ya que los dos pasos se realizan automáticamente. Placas como la Adafruit Feather HUZZAH y NodeMCU incluyen estas características.

En esta sección describiré los pasos que he usado en mi versión de NodeMCU. Para maximizar las opciones de éxito a la hora de subir el firmware es recomendable __primero borrar toda la flash__ del dispositivo __antes de subir el firmware de MicroPython__.

Utilizaremos la herramienta _esptool.py_ para subir el firmware a la placa. Puedes encontrar esta herramienta en [https://github.com/espressif/esptool/](https://github.com/espressif/esptool), o instalarla usando pip (deberás tener Python instalado antes en tu ordenador):

`pip install esptool`

Las versiones 1.3 en adelante soportan tanto Python 2.7 como Python 3.4 (o posteriores).

Con _esptool.py_ puedes borrar la flash con el siguiente comando:

`esptool.py --port /dev/ttyUSB0 erase_flash`

Y cargar el firmware usando:

`esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20200911-v1.13.bin`

En algunas placas más recientes de NodeMCU es posible que necesites especificar un modo [SPI Flash Mode](https://github.com/espressif/esptool/wiki/SPI-Flash-Modes). Normalmente querrás especificar la opción más rápida que sea compatible con tu dispositivo, pero la opción -fm dout (la opción más lenta de todas) es la más compatible. A continuación tienes las posibles opciones de velocidad a especificar (de más rápido a más lento). Si tras subir el firmware no consigues que arranque con MicroPython te sugiero que pruebes en orden las diferentes configuraciones hasta que encuentres la mínima velocidad estable:

```
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect -fm qio 0 esp8266-20200911-v1.13.bin
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect -fm qout 0 esp8266-20200911-v1.13.bin
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect -fm dio 0 esp8266-20200911-v1.13.bin
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect -fm dout 0 esp8266-20200911-v1.13.bin
```


Es posible que no reconozca directamente el comando `esptool.py`. Si es así, prueba a ejecutar los comandos anteriores de la siguiente manera:

```sh
python -m esptool --port /dev/ttyUSB0 erase_flash
python -m esptool --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20200911-v1.13.bin
python -m esptool --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect -fm dout 0 esp8266-20200911-v1.13.bin
```

Probablemente deberás cambiar el "puerto" dependiendo del puerto USB al que hayas conectado la placa y el Sistema Operativo (en Windows será algo como COM3 o COM4, etc.). También puede que debas reducir la velocidad de transferencia "--baud" si obtienes errores al cargar el firmware (i.e. reducir a 115200). El nombre y ruta del archivo de firmware también debe coincidir con el que tengas.

# Instalación de MicroPython en ESP32

En esta sección veremos como instalar MicroPython en una placa basada en el chip ESP32.

## Requerimientos

Lo primero que necesitarás, obviamente, es una placa basada en el chip ESP32. MicroPython soporta el chip ESP32 en general, yo uso la placa [ESP32-WROOM-32D](https://es.aliexpress.com/item/4000334618727.html?spm=a2g0o.productlist.0.0.416f600aB33Cda&algo_pvid=bd949aa6-11e4-4dab-bd45-944e18549441&algo_expid=bd949aa6-11e4-4dab-bd45-944e18549441-4&btsid=0b0a556e16085433534913503ed4a3&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_). 

Recuerdo el pinout de esta placa:

[![ESP-WROOM-32 pinout](https://components101.com/sites/default/files/component_pin/ESP32-Pinout.png)](https://components101.com/sites/default/files/component_pin/ESP32-Pinout.png)

## Obtener el firmware

Lo primero que se necesita es descargar el fichero .bin correspondiente al firmware más reciente de MicroPython. Puedes descargarlo desde la [página de descargas de MicroPython](http://micropython.org/download/esp32/).

Usaremos la última versión estable a fecha de escribir estas líneas y basado en la __API__ ESP IDF v3.x **SIN** SPIRAM:
* [esp32-idf3-20200902-v1.13.bin](http://micropython.org/resources/firmware/esp32-idf3-20200902-v1.13.bin)

## Cargar el firmware

Una vez descargado el fichero del firmware hay que cargarlo al dispositivo ESP32. Para maximizar las opciones de éxito a la hora de subir el firmware es recomendable __primero borrar toda la flash__ del dispositivo __antes de subir el firmware de MicroPython__.

Utilizaremos la herramienta _esptool.py_ para subir el firmware a la placa. Puedes encontrar esta herramienta en [https://github.com/espressif/esptool/](https://github.com/espressif/esptool), o instalarla usando pip (deberás tener Python instalado antes en tu ordenador):

`pip install esptool`

Las versiones 1.3 en adelante soportan tanto Python 2.7 como Python 3.4 (o posteriores).

Con _esptool.py_ puedes borrar la flash con el siguiente comando:

`esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash`

Y cargar el firmware con inicio de ejecución en 0x1000 usando:

`esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 460800 write_flash -z 0x1000 esp32-idf3-20200902-v1.13.bin`

Es posible que no reconozca directamente el comando `esptool.py`. Si es así, prueba a ejecutar los dos comandos anteriores de la siguiente manera:

```sh
python -m esptool --chip esp32 --port /dev/ttyUSB0 erase_flash
python -m esptool --chip esp32 --port /dev/ttyUSB0 --baud 460800 write_flash -z 0x1000 esp32-idf3-20200902-v1.13.bin
```

Probablemente deberás cambiar el "puerto" dependiendo del puerto USB al que hayas conectado la placa y el Sistema Operativo (en Windows será algo como **COM3** o **COM4**, etc.). También puede que debas reducir la velocidad de transferencia "--baud" si obtienes errores al cargar el firmware (i.e. reducir a 115200). El nombre y ruta del archivo de firmware también debe coincidir con el que tengas.

# Instalación del Editor Thonny IDE

La forma más sencilla de comenzar a programar en MicroPython con la placa ESP8266 o ESP32 es usando el editor Thonny IDE. Aunque hay otras maneras de programar en MicroPython, mi experiencia con Thonny IDE ha sido de las más fáciles para comenzar.

Este editor permite programar en python _normal_ para ordenadores, para raspberry y también en MicroPython para ESP8266 y ESP32. Lo mejor de todo es que conecta con la placa automáticamente y de forma transparente.

## Instalación

_(imágenes extraídas de randomnerdtutorials.com)_

La forma más sencilla de instalar el editor en Windows es descargándolo desde la propia página web:

* Navega a la web [https://thonny.org](https://thonny.org)

* Descarga la versión para Windows:

![](https://i1.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/thonny-download-f.png?w=750&quality=100&strip=all&ssl=1)

* Ejecuta el fichero _.exe_ descargado:

![](https://i1.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/0-Install-Thonny-Windows.png?w=466&quality=100&strip=all&ssl=1)

* Sigue las instrucciones de instalación. Simplemente pulsa _Next_.

* Una vez instalado abre el editor Thonny IDE. Se debería abrir una ventana como la que se muestra:
![](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/8-Install-Thonny-Windows.png?resize=768%2C672&quality=100&strip=all&ssl=1)


## Alternativa de Instalación

Como alternativa, si tienes python3 instalado, se puede instalar Thonny IDE usando el gestor de paquetes de python _pip3_:

`sudo pip3 install thonny`

El propio gestor de paquetes _pip3_ se encargará de buscar la aplicación e instalarla así como sus dependencias.

Si lo instalas así es probable que no aparezca ningún icono de aplicación. La forma de abrirlo será usando una _ventana de terminal_ y escribir:

`thonny`

Entonces debería abrirse la aplicación Thonny IDE.

# Configuración para ESP8266/ESP32

**Importante:** antes de comprobar la instalación, la placa ESP8266/ESP32 debe tener el _firmware_ de MicroPython ya instalado como se ha [explicado anteriormente](https://github.com/pensactius/Tutoriales/wiki/Programaci%C3%B3n-ESP8266-con-MicroPython/#cargar-el-firmware).
***

Conecta la placa al USB del ordenador. Para probar la instalación, hay que decirle a Thonny que queremos ejecutar el intérprete de MicroPython que hay instalado en la placa.

* Ve a **Tools > Options** y selecciona la pestaña **Interpreter**.

* Selecciona **MicroPython (ESP8266)** o **MicroPython (ESP32)** dependiendo del modelo que estés usando.

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/ThonnyIde_Interpreter.PNG)

* A continuación debes seleccionar el puerto al que está conectada la placa:

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/ThonnyIde_Port_ESP.PNG)

* El editor Thonny IDE debería estar ahora conectado a la placa y deberías ver el _prompt_ desde el intérprete de comandos.

![](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/3-thonny-ide-window-generic-micropython.png?w=690&quality=100&strip=all&ssl=1)

* Teclea el comando **help()** en el intérprete y deberías ver que éste te responde:

![](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/thonny-help.png?w=621&quality=100&strip=all&ssl=1)

Si ha respondido, todo funciona correctamente. Probemos a enviar más comandos.

Escribe lo siguiente en el intérprete de MicroPython para encender el LED interno de la placa

```Python
from machine import Pin
Pin(2, Pin.OUT).value(1)
```

![](https://i2.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/thonny-light-up-led.png?w=621&quality=100&strip=all&ssl=1)

Si usas una placa ESP8266 la lógica para encender el LED interno de la placa está invertida, deberías escribir lo siguiente:

```Python
from machine import Pin
Pin(2, Pin.OUT).value(0)
```

Si todo va bien, el LED interno de la placa se debería encender.

¡Felicidades! ¡La instalación de MicroPython ha sido todo un éxito!

# Vistazo Rápido a Thonny IDE
_([Información extraída de randomnerdtutorials.com](https://randomnerdtutorials.com/getting-started-thonny-micropython-python-ide-esp32-esp8266/))_

Si has llegado hasta aquí deberías tener:

* Thonny IDE instalado en tu ordenador
* ESP32/ESP8266 con el _firmware_ de MicroPython

Abre el editor Thonny IDE. Hay dos partes diferenciadas: el **Editor** y el **Shell/Intérprete MicroPython**:

![](https://i1.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/01/thonny-ide-Copy.png?resize=527%2C416&quality=100&strip=all&ssl=1)

* La sección del **Editor** es dónde escribes el código y editas los ficheros de python _.py_. Se pueden abrir múltiples archivos al mismo tiempo y el editor abrirá una pestaña nueva para cada uno.

* En el **Shell/Intérprete MicroPython** se pueden ejecutar comandos que se _interpretan_ inmediatamente por la placa ESP sin necesidad de cargar ficheros a la placa. Puedes usar esta zona para probar comandos o una idea de forma rápida. Esta sección también muestra información sobre el estado de ejecución de programas, errores de carga, de sintaxis, muestra mensajes, etc. 

# Ejecución de Tu Primer Programa

Para familiarizarte con el proceso de escribir un programa y ejecutarlo en la placa ESP32/ESP8266, vamos a crear un _script_ muy sencillo que hará parpadear el LED interno de la placa ESP8266 o ESP32.

## Creación del archivo main.py en la placa

Cuando abres el editor Thonny IDE por primera vez se muestra un archivo llamado _untitled_ (sin nombre). Clica el icono de guardar, Thonny IDE nos preguntará dónde queremos guardar: en nuestro ordenador o en la placa ESP32/ESP8266. 

Vamos a guardar el archivo directamente en la placa. Para ello pulsamos en _MicroPython Device_

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/Thonny_Save_Where.PNG)

Nos preguntará ahora el nombre del archivo, lo llamaremos _main.py_

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/Thonny_Save_Name.PNG?raw=true)

El editor debería tener ahora una pestaña llamada _main.py_. A la izquierda en _Files_ se muestra los archivos que hay ahora en la placa ESP32/ESP8266 y los archivos locales en tu ordenador.

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/ThonnyIde_Main.PNG)

El código que usaremos para parpadear el LED es el siguiente:

```python
from machine import Pin
from time import sleep_ms

led = Pin(2, Pin.OUT)

while True:
  led.value (not led.value())
  sleep_ms (250)
```

## Ejecutar el programa

Para ejecutar el programa basta con pulsar el botón _Run Current Script_ (el botón verde) o pulsar _F5_. Esto ejecutará el script directamente en el ESP32/ESP8266. Si aún no hemos guardado el archivo, Thonny IDE nos preguntará dónde guardarlo como se explicó en el apartado anterior.

Para detener la ejecución del programa pulsa el botón _Stop_. 

![](https://github.com/pensactius/Tutoriales/blob/main/wiki/assets/ThonnyIde_RunStop.PNG)

Con el programa detenido prueba a _resetear_ la placa: pulsa el botón `EN` (ESP32) o `RST` (ESP8266). Verás que el LED empieza a parpadear.

***
**Nota:** En mis pruebas he visto que si reinicias la placa mientras IDE Thonny está ejecutando el programa _main.py_ el editor se vuelve inestable y comienza a dar errores. Asegúrate de parar cualquier programa en ejecución pulsando el botón _Stop_.
***

Al arrancar MicroPython en placas ESP8266, ejecuta el contenido del archivo _boot.py_ y a continuación, el archivo _main.py_. Es por eso que, al reiniciar la placa ESP8266, se ejecuta el programa _main.py_ y el LED comienza a parpadear.

