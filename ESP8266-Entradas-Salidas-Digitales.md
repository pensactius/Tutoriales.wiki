_(Información extraída de [RANDOM NERD TUTORIALS](https://randomnerdtutorials.com/esp8266-nodemcu-digital-inputs-outputs-arduino/))_

# ESP8266 Salidas Digitales

Antes de nada habrá que configurar el pin como `Salida`. Usaremos la función de Arduino `pinMode()` como se muestra:

```C++
pinMode(GPIO, OUTPUT);
```

Para controlar el valor de la salida digital usaremos la función `digitalWrite()`, que acepta como argumento, el GPIO que queremos controlar, y el estado, `HIGH` (1) o `LOW` (0).

```C++
digitalWrite(GPIO, STATE);
```

# ESP8266 Entradas Digitales

Primero configuraremos el pin como entrada, usaremos la función `pinMode()`:

```C++
pnMode(GPIO, INPUT);
```

Para leer una entrada digital, como un pulsador, usaremos la función `digitalRead()`, que acepta como argumento, el GPIO que queremos leer:

```C++
digitalRead(GPIO);
```

> TODO: traducir [GPIOs que se pueden usar](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/)