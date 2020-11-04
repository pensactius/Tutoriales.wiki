![](https://images-na.ssl-images-amazon.com/images/I/71ZHBaHplQL._AC_SX425_.jpg)

En este tutorial veremos como interpretar las señales que llegan de una emisora RC (Radio Control) desde Arduino para mover motores DC o Servo.

# Protocolos de comunicación RC


Existen multitud de _protocolos_ de comunicación entre emisor/receptor, es decir, la forma en que la emisora y el receptor _hablan_ entre ellos. Algnos de estos protocolos son universales entre diferentes marcas de Radio Frecuencia, pero otros son exclusivos de la marca. Algunos de estos protocolos se muestran a continuación:

* PWM (universal)
* PPM (universal)
* PCM (universal)
* SBUS (Futaba, Frsky)
* IBUS (Flysky)
* etc.

Algunas emisoras permiten alternar entre un modo universal, como PWM y el modo propio (p.ej. SBUS).

> 
> **ATENCIÓN**
>
> Este tutorial requiere de un _combo_ emisora/receptor de Radio Control que permitan el uso de `PWM` como medio de comunicación entre ellos.

# PWM - Pulse Width Modulation

Este es un método bastante común usado en Radio Control. En los viejos tiempos cuando sólamente había aviones RC fijos, los receptores usaban señales PWM estandard directamente para controlar los _servos_ o los _ESC_. A día de hoy esta tecnología se sigue usando en muchos modelos.

PWM son las siglas de _Pulse Width Modulation_. Es una señal en la que la longitud de los pulsos indica la posición del servo. La longitud del pulso normalmente varía entre 1000us (microsegundos) y 2000us.

Los receptores RC que usan protocolo PWM suelen ser bastante baratos y comunes. El problema es la gran cantidad de cables que usan, por eso ahora se suelen usar otros protocolos con menos cables como SBUS o PPM (especialmente para drones).

# Control Remoto con Arduino

Una emisora RC típica tiene varias _superfícies de control_, como ruedas o joysticks y algunas palancas como interruptores adicionales. Cada _grado de libertad_ que proporciona la emisora tiene asociado un _canal_. Por ejemplo, uno de los joysticks controla dos canales (x, y), mientras un interruptor puede que controle otro. Las emisoras pueden tener desde tres canales hasta ocho o nueve. Lo típico suele ser entre 4 y 6 canales.

# Conexión con Arduino

Vamos a realizar una conexión simple, de momento, para ver el tipo de señal que recibimos _en crudo_ desde la emisora. En la figura se muestra un receptor de seis canales, pero sólamente vamos a usar tres por ahora. Esto significa que necesitamos tres pines digitales para leer la entrada de cada canal, así como 5V para alimentar el receptor. El diagrama siguiente muestra la conexión a realizar:

![](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/RCReceivers/RC_Rec_bb.jpg)

El programa de Arduino leerá directamente la señal que viene del receptor. El _lenguaje_ de la emisora es, en realidad, el típico PWM usado para controlar el movimiento de un servo. Arduino tiene una función para leer este tipo de pulsos y devolver la longitud de estos en milisegundos. Esta función se llama `pulseIn()`. Veamos un simple ejemplo que muestra la señal recibida por cada canal desde el receptor:

```C++
/*
  RC PulseIn Serial Read out
  By: Nick Poole
  SparkFun Electronics
  Date: 5
  License: CC-BY SA 3.0 - Creative commons share-alike 3.0
  use this code however you'd like, just keep this license and
  attribute. Let me know if you make hugely, awesome, great changes.

  Modificado por: Andrés Mata
*/

int ch1; // Here's where we'll keep our channel values
int ch2;
int ch3;

void setup() {

  pinMode(2, INPUT); // Set our input pins as such
  pinMode(3, INPUT);
  pinMode(4, INPUT);

  Serial.begin(9600); // Pour a bowl of Serial

}

void loop() {

  ch1 = pulseIn(2, HIGH, 25000); // Read the pulse width of
  ch2 = pulseIn(3, HIGH, 25000); // each channel
  ch3 = pulseIn(4, HIGH, 25000);

  Serial.print("Channel 1: ");   // Print the value of
  Serial.print(ch1);             // each channel

  Serial.print(" Channel 2: ");
  Serial.print(ch2);

  Serial.print(" Channel 3: ");
  Serial.println(ch3);

  delay(100); // I put this here just to make the terminal
  // window happier
}
```

Si consultas la [documentación oficial](https://www.arduino.cc/reference/en/language/functions/advanced-io/pulsein/) de la función `pulseIn()` verás que hay dos modos de usarla: con dos o tres argumentos:

   **`pulseIn(pin, value)`**

   **`pulseIn(pin, value, timeout)`**

  * **`pin`** - Pin de la placa desde el cuál leer el pulse.
  * **`value`** - Tipo de pulso a leer HIGH o LOW.
  * **`timeout`** (opcional) - tiempo de espera en microsegundos para recibir el pulso; por defecto un segundo.

Hemos usado la versión de tres argumentos para reducir el tiempo de espera entre pulsos.

> **OBERVACIÓN**
>
> En mi caso, he tenido que aumentar el tiempo de espera; ya que no recibía bien los valores del tercer canal. He cambiado las siguientes líneas:

```C++
  ch1 = pulseIn(5, HIGH, 25000); // Read the pulse width of 
  ch2 = pulseIn(6, HIGH, 25000); // each channel
  ch3 = pulseIn(7, HIGH, 25000);
```

por

```C++
  ch1 = pulseIn(5, HIGH, 50000); // Read the pulse width of 
  ch2 = pulseIn(6, HIGH, 50000); // each channel
  ch3 = pulseIn(7, HIGH, 50000);
```

La función `pulseIn()` devuelve la longitud del pulso en microsegundos, y así es cómo leemos las señales PWM recibidas. Si todo va bien, deberías ver los valores recibidos por el monitor serie de Arduino. 

Estos números probablemente no tengan mucho significado ahora, pero deberían oscilar entre 1000 y 2000. Lo que importa de verdad es que al mover algunas de las superfícies de control de la emisora el valor asociado a ese canal debería cambiar. 

Qué canal está asociado a cada función depende de la configuración de la emisora. Una forma de descubrirlo sería mover las palancas, joysticks e interruptores pero sólo uno cada vez. Anota qué canal cambia de valor en cada momento.

En general, las emisoras permiten seleccionar enre diferentes _modos_ que determinan qué superfícies controlan cada canal. En la siguiente ilustración se muestra la configuración de canales en _Modo 2_ para una emisora Turnigy TGY 9X:

![](https://images.squarespace-cdn.com/content/v1/51366d91e4b0f24e710c885f/1380891490074-8VJM1DRCN0QOZSTWVT2H/ke17ZwdGBToddI8pDm48kDHPSfPanjkWqhH6pl6g5ph7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0mwONMR1ELp49Lyc52iWr5dNb1QJw9casjKdtTg1_-y4jz4ptJBmI9gQmbjSQnNGng/PA030081.jpg)

Resumiendo esta figura indica lo siguiente:

* Joystick Izquierdo - Canal 4 (X), Canal 3 (Y)
* Joystick Derecho - Canal 1 (X), Canal 2 (Y)

De modo que si movemos el joystick izquierdo arriba y abajo (Y) veremos cambiar los valores del canal 3.

# Control de motores DC con RC

Veamos ahora cómo podemos usar la emisora y el receptor RC para controlar dos motores DC. Necesitarás los siguientes 

