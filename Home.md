# Descripción del Proyecto
Este repositorio hace parte del proyecto final para la materia Sistemas Embebidos (2022-1) de la Universidad Nacional de Colombia. En este wiki se va a hacer una documentación detallada de los objetivos generales y específicos del proyecto, las características técnicas del mismo y el proceso de toma de decisiones para llegar a desarrollarlo.

## Objetivos
Inicialmente se plantea desarrollar un sistema que sea capaz de leer audiolibros a una persona de la tercera edad, que no tiene smartphone ni mucha afinidad por la tecnología. Para lograr esto, nos propusimos a crear un sistema embebido que tenga una interfaz de usuario detallada pero fácil de usar con botones físicos, una recolección de audiolibros de la nube que no requiera que el usuario los de descargue manualmente y un sistema de audio que cuente con un buen sonido. El esquema general de lo que se quiere lograr se puede ver a continuación.

![image](https://user-images.githubusercontent.com/37418752/169307154-3fea7118-0a71-4bf4-b7c6-fd1f40957622.png)


# Características técnicas
A continuación, se va a hacer la justificación de cuales fueron los componentes que se decidieron utilizar para el proyecto. Estos componentes van desde el microcontrolador escogido, pasando por el lenguaje de programación en el que se va a desarrollar el software y el hardware con el que se va a desarrollar el sistema embebido. Se incluyen algunas anotaciones con estampillas de tiempo en donde se documentan los momentos en los que se hicieron adiciones o modificaciones a los componentes escogidos.

## Microcontrolador - ESP32
El microcontrolador escogido fue la ESP32, específicamente el módulo ESP32-WROOM-32. Se seleccionó este módulo por varios factores. Primero que todo, es importante resaltar que tanto el módulo como la tarjeta de desarrollo son muy asequibles, con un precio que varia entre los $20,000 y $35,000 COP. Sin embargo, a pesar de tener este precio, la tarjeta es de muy buena calidad, con suficiente capacidad de memoria y velocidad de procesamiento para llevar a cabo las tareas necesarias para el proyecto. Además de esto, la ESP32 tiene la facilidad de que cuenta con capacidades WiFi y Bluetooth integradas, sin necesidad de adjuntar una antena. Todo esto, combinado con el hecho de que es una tarjeta muy popular de la que se encuentra mucha documentación en línea hizo que fuera una selección muy clara.

## Lenguaje de desarrollo - Micropython
Ya habiendo decidido la tarjeta de desarrollo que se iba a utilizar para el proyecto, el siguiente paso fue determinar el lenguaje de programación en el cual lo íbamos a desarrollar. Para tomar esta decisión la primera consideración que se tomó fue que el lenguaje fuera compatible con la ESP32. Afortunadamente, otro de los puntos fuertes de esta tarjeta es que su arquitectura es compatible con muchos lenguajes de programación. La decisión final de que lenguaje utilizar fue entre C++, Micropython, eLua y Zephyr OS. Todos estos lenguajes presentan algunas ventajas clave, sin embargo, la decisión final fue hacer el desarrollo del proyecto en Micropython (_Marzo 29_). Esta decisión fue justificada por tres factores clave: primero, tomamos en consideración el hecho de que Python es un lenguaje de código abierto muy popular, del cual se pueden encontrar miles de librerías libres con una muy buena documentación, segundo, Python también es conocido por tener mucha facilidad para acceder a recursos web, punto clave para lo que queríamos lograr con el proyecto y tercero es el hecho de que múltiples integrantes del equipo ya tenían experiencia previa con este lenguaje.

## Hardware
Los periféricos mínimos necesarios para el correcto funcionamiento del Audio Player son los siguientes:  

### Interfaz Gráfica
Es necesaria la implementación de una interfaz gráfica para proporcionar un entorno visual sencillo que permita al usuario obtener la información y las acciones disponibles del sistema. Para esto se consideraron dos tipos de displays, un LCD y un Oled. En este caso se escogió el display LCD 16x2 ya que su costo es menor y además, junto con un módulo de comunicación serial I2C permite reducir los pines de conexión de 16 a solamente 4; en la siguiente imagen se muestra el módulo I2C utilizado:

![Modulo-I2C-LCD-2-x16-La-Casa-de-la-Banda](https://user-images.githubusercontent.com/36159520/171510225-16f253aa-c746-4613-a324-f2b796d8d2a3.jpg)

La integración del display LCD y el módulo de comunicación serial para reducir el número de conexiones se muestra en la siguiente imagen:

![modulo-adaptador-lcd-a-i2c](https://user-images.githubusercontent.com/36159520/171510359-8f469a0f-928b-475e-8f8d-453037ec4f5e.jpg)
![displayI2C](https://user-images.githubusercontent.com/36159520/171510433-993249a7-3a93-4e25-acaa-5755838ab281.jpg)

La prueba del funcionamiento de este módulo se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.

### Interfaz Física

Es necesaria la implementación de una interfaz física que permita al usuario navegar a través de las opciones proporcionadas por el sistema en conjunto con la interfaz gráfica. Para esto se tuvo en cuenta el uso de los componentes que se muestran a continuación:

- Pad numérico matricial 4x5: Se consideró debido a la cantidad de opciones que ofrece, pues cuenta con un total de 20 botones que pueden ser muy útiles en la implementación de la navegación de usuario. Sin embargo su conexión es bastante compleja y su manejo puede llegar a ser poco intuitivo.
![Pad-númerico](https://http2.mlstatic.com/D_NQ_NP_2X_969376-MCO43644477483_102020-F.webp)

- Joystick: A pesar de que este módulo es más costoso que el pad matricial, se consideró debido a que su manejo es muy intuitivo y no requiere un esfuerzo visual para navegar a través del interfaz gráfico, sin embargo, ofrece un número de opciones de manejo menor.

![DUAL_AXIS_XY_JOYSTICK_MODULE_ARDUINO](https://user-images.githubusercontent.com/36159520/171501545-06c47605-cdc3-4d6f-9a52-ce5a3109c87c.jpg)

En este caso se eligió el Joystick KY-023 ya que es el más común comercialmente. Debido a que el número de opciones es limitado en comparación al pad matricial, se añadieron 4 botones al interfaz físico para agregar opciones en la navegación de usuario.  La prueba del módulo del Joystick se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.
 

### Amplificador de audio
El proyecto está basado en la reproducción de audio, por lo tanto es necesario implementar un módulo capaz de amplificar las señales de audio y de entregar la potencia necesaria para los altavoces o parlantes. Por proyectos anteriores se contaba con un parlante de 3W, por lo cual se consideraron los amplificadores TDA7266, LM386 y HXJ8002 los cuales cuentan con características similares, así que los tres podrían ser implementados en el proyecto. Sin embargo, en la búsqueda del amplificador se encontró el módulo MAX98357A basado en la comunicación I2S, lo cual facilita la codificación en Micropython y también es capaz de proporcionar la potencia necesaria, además, gracias a la cantidad de documentación que hay disponible su implementación es bastante sencilla. Por lo anterior se escoge el módulo MAX98357A, el cual se muestra a continuación:


![Amplificador-de-Audio-MAX98357-I2S-3W-clase-D-1](https://user-images.githubusercontent.com/36159520/171502083-83404498-9c7c-46b6-8ae9-e57624e577f0.jpg)

El código realizado para la prueba del módulo se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.


### Almacenamiento externo

En un principio se considera el uso de un almacenamiento externo para el almacenamiento de los audio libros que serán reproducidos posteriormente por el AudioPlayer, por lo tanto se utiliza un módulo lector de memoria Micro SD card, el cual permite el acceso a una memoria mucro SD por medio de comunicación SPI (en el módulo las señales de control están claramente etiquetadas). El módulo incluye un chip MC74VHCT125A como circuito de conversión de voltaje lógico para comunicarse a 3.3V o 5V.

![modulo-lector-de-memoria-micro-sd-card](https://user-images.githubusercontent.com/36159520/171507938-6dfc81f7-b10e-4d83-a4d4-69c1d6d9b9d7.jpg)

El código realizado para la prueba del módulo se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.

### Alimentación




# Desarrollo del Proyecto

## Prueba de los módulos individuales
A continuación, se presenta los códigos y métodos usados para las pruebas de funcionamiento individuales de cada uno de los módulos antes del montaje completo del proyecto y así garantizar el correcto funcionamiento de cada uno de ellos.

### Amplificador MAX98357A (I2S)

En la búsqueda de un módulo capaz de proporcionar la suficiente potencia para un parlante de 3W se haya el amplificador MAX98357A, se hace uso de este amplificador ya que cuenta con la potencia que se requiere para entregar al parlante además de la documentación disponible que hay acerca de este módulo permite su buen entendimiento y manejo para la realización del proyecto, este módulo está basado en una de las comunicaciones más tradicionales I2S lo que facilita la codificación en Microphyton gracias a la documentación disponible que hay acerca de este tipo de comunicación.


A continuación, se muestra el código implementado para la verificación de su funcionamiento.

```python
Anexar codigo 
```


### Lector de tarjeta MicroSD

El modulo usado en este caso es el módulo lector de memoria Micro SD Card, este modulo permite acceder a la memoria micro SD en modo SPI, las señales de control se etiquetan claramente con los nombres de las señales en dicho bus de comunicaciones. Soporta tarjetas micro SD que es la usada en este proyecto donde se almacenaran los audiolibros, por esta razón es el modulo que se elige. Incluye el chip MC74VHCT125A como circuito de conversión de voltaje lógico para comunicarse a 3.3V o 5V.




las conexiones correspondientes se pueden visualizar en el propio código hacia la ESP32 para realizar la respectiva prueba, el código usado es el siguiente:

```python
import os
from machine import Pin, SoftSPI
from sdcard import SDCard

spisd = SoftSPI(-1,
                miso=Pin(13),
                mosi=Pin(12),
                sck=Pin(14))
sd = SDCard(spisd, Pin(27))

print('Directory: {}'.format(os.listdir()))
vfs=os.VfsFat(sd)
os.mount(vfs, '/sd')
print('Directory: {}'.format(os.listdir()))
os.chdir('sd')
print('Directory SD: {}'.format(os.listdir()))
```
Considere que se hace la importación del archivo sdcard.py anexo en las carpetas de código anexas a este proyecto. con este código de prueba se espera que en el módulo sea capaz de acceder a las subcarpetas hasta llegar al directorio de la SD donde va a mostrar el listado de los de los archivos almacenados en la tarjeta SD. 


### Joystick
El módulo Joystick usado para este proyecto es el KY-023 que se muestra a continuación, se hace uso de este módulo porque es el estándar comercial encontrado en la mayoría de las tiendas electrónicas además de su fácil e intuitivo uso para su posterior programación.




las conexiones correspondientes se pueden visualizar en el propio código hacia la ESP32 para realizar la respectiva prueba, el código usado es el siguiente:

```python
from machine import Pin, ADC
from time import sleep_ms

x = ADC(Pin(34))
y = ADC(Pin(35))

x.atten(ADC.ATTN_11DB)
y.atten(ADC.ATTN_11DB)

sw = Pin(26, Pin.IN, Pin.PULL_UP)

while True:
    x_val = x.read()
    y_val = y.read()
    print("Current_position:{},{}".format(x_val,y_val))
    print('Pin_Value=',sw.value())
    sleep_ms(300)
    

```

Esto con el fin de visualizar en el panel de ejecución los valores arrojados de cada pin en el eje X y el eje Y, a su vez del valor correspondiente a el pin de el botón sw, el cual tendrá un valor de 1 (uno) al no oprimirlo y un valor de 0 (cero) al oprimirlo, con respecto a los valores observados de los ejes X y Y se espera observar que valores sean los que se ven nombrados como PinDig en la siguiente imagen al mover el Joystick hacia las direcciones indicadas.

![pindig](https://user-images.githubusercontent.com/36159520/171506510-b0ed2d72-1b74-420d-9f19-7df3282c9f28.png)



### Display LCD (I2C)

Hay algunas cosas que debe considerar acerca de este módulo, pues este consiste en la unión de dos módulos distintos, el módulo serial I2C y el módulo LCD display 16x2 , esto se hace con el fin de reducir el número de pines a usar para optimizar tanto la programación como las cantidades de conexiones a usar para el uso de este módulo LCD, reduciéndolo de 16 conexiones a solamente 4 gracias al sistema de comunicación serial proporcionado por el módulo I2C que se muestra a continuación.



El código usado para la realización del test de la pantalla LCD se muestra en el siguiente código donde también se puede observar los pines usados para la conexión de este módulo, nuevamente considere que se hace la importación de los archivos lcd_api.py y i2c_lcd.py anexos también en la carpeta de test en los códigos.

```python
from time import sleep_ms, ticks_ms
from machine import I2C, Pin
from i2c_lcd import I2cLcd

DEFAULT_I2C_ADDR = 0X27

i2c=I2C(scl=Pin(22), sda=Pin(21), freq=400000)
lcd = I2cLcd(i2c, DEFAULT_I2C_ADDR,2,16)
```
donde puede realizar las pruebas con el comando 

```python
lcd.putstr('hello world')
```
Se espera a que el texto (hello world) sea mostrado en la pantalla del display LCD.

## Integración del Software

### Menu a partir de jpoystick, microSD y LCD

Inicialmente se realiza la integración de los módulos Joystick, LCD y Lector micro SD para la construcción de una interfaz sencilla e intuitiva para el usuario, con la estructura de un menú listado, donde se pretende mostrar en la pantalla LCD el nombre de los archivos, carpetas y subcarpetas que se encuentran almacenados en la memoria SD, y así mismo se pretende navegar por medio de la palanca del módulo Joystick, si se detecta que la palanca baja o sube, se señalara con una flecha el archivo que esta sobre seleccionado subiendo y bajando esa flecha, para un mejor entendimiento de la navegabilidad.

Para esto se realiza el siguiente código donde se observa la integración de estos módulos:

```python
from time import sleep_ms, ticks_ms
from machine import I2C, Pin
from i2c_lcd import I2cLcd
from machine import Pin, ADC, SoftSPI
from time import sleep_ms
from sdcard import SDCard

x = ADC(Pin(34))
y = ADC(Pin(35))

x.atten(ADC.ATTN_11DB)
y.atten(ADC.ATTN_11DB)

sw = Pin(26, Pin.IN, Pin.PULL_UP)

DEFAULT_I2C_ADDR = 0X27

i2c=I2C(scl=Pin(22), sda=Pin(21), freq=400000)
lcd = I2cLcd(i2c, DEFAULT_I2C_ADDR,2,16)

threshold = 500
directorio = ['uno', 'dos', 'tres', 'cuatro', 'cinco']
pos = 0

lcd.clear()
lcd.putstr('{}\n{}'.format(directorio[pos],directorio[pos+1]))

while True:
    x_val = x.read()
    y_val = y.read()
    if y_val < threshold:
        pos = pos-1
        if pos<0:
            pos=0
    elif y_val > 4095-threshold:
        pos = pos+1
        if pos>len(directorio)-1:
            pos = len(directorio)-1

    lcd.clear()
    if pos == len(directorio)-1:
        lcd.putstr('{}\n>{}'.format(directorio[pos-1],directorio[pos]))
    else:
        lcd.putstr('>{}\n{}'.format(directorio[pos],directorio[pos+1]))
    sleep_ms(300)
    
```

Logrando el siguiente resultado:



## Desarrollo de la placa en KiKad

En esta sección se encontrara el diseño del sistema embebido por medio del programa de diseño de PCBs Kicad, en la siguiente imagen se puede observar el diseño final del esquemático donde se especifican todas las conexiones más algunos módulos que se añadieron el diseño adecuado y funcionamiento del sistema embebido.

### Esquemático

![image](https://user-images.githubusercontent.com/37418752/169318775-b1c75b93-2909-46ce-99ac-f21472453197.png)

En este imagen se puede observar el esquemático donde se encuentran los módulos ya mencionados como, el Joystick, la pantalla LCD, el amplificador Max junto con la bocina y el módulo MicroSD, además en este esquemático se incorporaron módulos y elementos adicionales para garantizar su funcionamiento de manera correcta, profundizando en ellos se encuentra, un elevador y un reductor de voltaje, 4 botones, dos leds, un módulo RS232 y un módulo de alimentación y carga para añadir una batería además de elementos adicionales como resistencias y capacitancias que se profundizará más adelante.

# Módulo RS232

Este módulo es seleccionado e incorporado al diseño ya que el módulo ESP32 que se va a implementar en el sistema embebido es el siguiente:

![modulo-esp-wroom-32-esp32-wifi](https://user-images.githubusercontent.com/36159520/171522305-b8579198-1955-4647-af13-f5b7c0e32c3b.jpg)

Como se observa no es el módulo convencional que tiene ya dispuesto los pines correspondientes para su respectiva programación, dado este inconveniente surge la necesidad de encontrar el módulo capaz de realizar la conexión con la ESP32 para incorporar el respectivo código y así poder programar el módulo ESP32, para esto se selecciona el módulo conversor USB a serial RS232 mostrado a continuación.

![rs232](https://user-images.githubusercontent.com/36159520/171522733-846b1c8e-6ebc-4e48-a032-1dcc16e17c52.png)

# Alimentación del sistema embebido

En la parte superior derecha se puede observar toda la sección de alimentación de este sistema embebido, donde se encuentra el módulo de alimentación Tp4056 USB que se muestra en la siguiente imagen.

![Modulo-Cargador-Batería-de-LiPo-1A-Micro-Usb-5V-1](https://user-images.githubusercontent.com/36159520/171523591-477ddf49-f5d3-4cf8-9464-0a1d59a610fb.jpg)

Como se observa cuenta con las salidas B- y B+ correspondientes a las conexiones de la batería y las salidas out- y out+ que se dirigen al sistema embebido para su respectiva alimentación.

Otros módulos reguladores de voltaje son usados para la alimentación de los diferentes módulos mencionados, estos son necesarios debido a que la batería usada tiene un voltaje de salida de 3.7V aproximadamente y los módulos mencionados anteriormente trabajan a 3.3V o a 5V, por lo que es necesario elevar o reducir el voltaje de salida de la batería a cada módulo con su valor correspondiente de alimentación distribuido en el sistema embebido.

El módulo reductor de voltaje es el LM2596 que es presentado a continuación:

![LM2596-Reductor-de-voltaje-DC-DC](https://user-images.githubusercontent.com/36159520/171524264-5bb4aefd-01e5-4b9d-9129-bea265bf6695.jpg)

Finalmente el modulo elevador de voltaje usado es el XL6009E1 para su implementación que es el siguiente:

![elevador_voltaje_dagoppi](https://user-images.githubusercontent.com/36159520/171524465-5d137cf3-7120-4432-ae12-6cc93e45bb20.jpg)

### PCB

En el diseño de la PCB fue necesario realizar el diseño de las huellas de cada uno de los elementos a excepción de los leds, los capacitores y resistencias y la ESP32, luego de la integración de los módulos en una placa de 10cmx10cm con sus debidas conexiones y diseño de los caminos se obtiene el siguiente resultado

![huellaPCB](https://user-images.githubusercontent.com/36159520/171525208-4f95be36-1f56-4dc2-93c3-b43a72ad7987.png)

para un mejor entendimiento se muestra su modelación en 3D:

![pcb3d2](https://user-images.githubusercontent.com/36159520/171525205-25b2a018-44cd-4bdd-8be8-0091e125b651.png)
![pcb3d](https://user-images.githubusercontent.com/36159520/171525207-1c8b5fcc-8e6e-4030-9103-8cac2d4e70fb.png)



## Diseño de la carcasa
