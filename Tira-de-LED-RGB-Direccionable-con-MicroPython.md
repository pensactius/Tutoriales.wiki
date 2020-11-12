Tira de LEDs RGB Direccionables

MicroPython permite controlar tiras de leds RGB direccionables tipo _NeoPixels_ directamente. Veamos algunos ejemplos sencillos.

```python
import machine, neopixel

np = neopixel.NeoPixel(machine.Pin(4), 8)

np[0] = (255, 0, 0)     # primer led rojo, máximo brillo
np[1] = (0, 128, 0)     # segundo led verde, 1/2 de brillo
np[2] = (0, 0, 64)      # tercer led azul, 1/4 de brillo

np.write()              # muestra el estado de los LEDs
```

En primer lugar importamos las librerías necesarias para el control de pines (machine) y de la tira de leds (neopixel).

```python
import machine, neopixel
```

A continuación creamos un objeto de tipo _NeoPixel_ que permitirá controlar los LEDs. Al crear el objeto le decimos que la tira está conectada al `GPIO 4` (D2) y que queremos controlar 8 leds.

```python
np = neopixel.NeoPixel(machine.Pin(4), 8)
```

Accedemos a cada LED mediante su índice correspondiente (comenzando por 0) y asignamos el color deseado mediante una _tupla_ con los tres valores RGB.

```python
np[0] = (255, 0, 0)     # primer led rojo, máximo brillo
np[1] = (0, 128, 0)     # segundo led verde, 1/2 de brillo
np[2] = (0, 0, 64)      # tercer led azul, 1/4 de brillo
```

Hasta ahora únicamente hemos cambiado los datos del objeto, pero éste no es más que una abstracción del mundo real. Físicamente la tira de leds no muestra el estado hasta que no llamamos al método _write()_.

```python
np.write()              # muestra el estado de los LEDs
```