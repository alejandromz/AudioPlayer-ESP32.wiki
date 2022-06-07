# Descripción del Proyecto
Este repositorio hace parte del proyecto final para la materia Sistemas Embebidos (2022-1) de la Universidad Nacional de Colombia. En este wiki se va a hacer una documentación detallada de los objetivos generales y específicos del proyecto, las características técnicas del mismo y el proceso de toma de decisiones para llegar a desarrollarlo.

## Objetivos
La motivación principal del proyecto es desarrollar un sistema capaz de leer audiolibros a una persona de la tercera edad, que no tiene smartphone ni mucha afinidad por la tecnología. Para lograr esto, nos propusimos a crear un sistema embebido que tenga una interfaz de usuario detallada pero fácil de usar con botones físicos, una recolección de audiolibros de la nube que no requiera que el usuario los de descargue manualmente y un sistema de audio que cuente con un buen sonido. El esquema general de lo que se quiere lograr se puede ver a continuación.

![image](https://user-images.githubusercontent.com/37418752/169307154-3fea7118-0a71-4bf4-b7c6-fd1f40957622.png)


# Características técnicas
A continuación, se va a hacer la justificación de cuales fueron los componentes que se decidieron utilizar para el proyecto. Estos componentes van desde el microcontrolador escogido, pasando por el lenguaje de programación en el que se va a desarrollar el software y el hardware con el que se va a desarrollar el sistema embebido. Se incluyen algunas anotaciones con estampillas de tiempo en donde se documentan los momentos en los que se hicieron adiciones o modificaciones a los componentes escogidos.

## Microcontrolador - ESP32
El microcontrolador escogido fue la ESP32, específicamente el módulo ESP32-WROOM-32. Se seleccionó este módulo por varios factores. Primero que todo, es importante resaltar que tanto el módulo como la tarjeta de desarrollo son muy asequibles, con un precio que varia entre los $20,000 y $35,000 COP. Sin embargo, a pesar de tener este precio, la tarjeta es de muy buena calidad, con suficiente capacidad de memoria y velocidad de procesamiento para llevar a cabo las tareas necesarias para el proyecto. Además de esto, la ESP32 tiene la facilidad de que cuenta con capacidades WiFi y Bluetooth integradas, sin necesidad de adjuntar una antena. Todo esto, combinado con el hecho de que es una tarjeta muy popular de la que se encuentra mucha documentación en línea hizo que fuera una selección muy clara.

## Lenguaje de desarrollo - Micropython
Ya habiendo decidido la tarjeta de desarrollo que se iba a utilizar para el proyecto, el siguiente paso fue determinar el lenguaje de programación en el cual lo íbamos a desarrollar. Para tomar esta decisión la primera consideración que se tomó fue que el lenguaje fuera compatible con la ESP32. Afortunadamente, otro de los puntos fuertes de esta tarjeta es que su arquitectura es compatible con muchos lenguajes de programación. La decisión final de que lenguaje utilizar fue entre C++, Micropython, eLua y Zephyr OS. Todos estos lenguajes presentan algunas ventajas clave, sin embargo, la decisión final fue hacer el desarrollo del proyecto en Micropython (_Marzo 29_). Esta decisión fue justificada por tres factores clave: primero, tomamos en consideración el hecho de que Python es un lenguaje de código abierto muy popular, del cual se pueden encontrar miles de librerías libres con una muy buena documentación, segundo, Python también es conocido por tener mucha facilidad para acceder a recursos web, punto clave para lo que queríamos lograr con el proyecto y tercero es el hecho de que múltiples integrantes del equipo ya tenían experiencia previa con este lenguaje.

## Hardware
Después de definir las especificaciones funcionales del proyecto, el siguiente paso fue definir las especificaciones técnicas del mismo. En este proceso, fue fundamental definir los módulos físicos que iban a componer el hardware del sistema.  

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

En este caso se eligió el Joystick KY-023 ya que es el más común comercialmente. Debido a que el número de opciones es limitado en comparación al pad matricial, se añadieron 2 botones al interfaz físico para agregar opciones en la navegación de usuario y otros dos botones para facilitar el encendido y apagado del sistema. La prueba del módulo del Joystick se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.
 

### Amplificador de audio
El proyecto está basado en la reproducción de audio, por lo tanto es necesario implementar un módulo capaz de amplificar las señales de audio y de entregar la potencia necesaria para los altavoces o parlantes. Por proyectos anteriores se contaba con un parlante de 3W, por lo cual se consideraron los amplificadores TDA7266, LM386 y HXJ8002 los cuales cuentan con características similares, así que los tres podrían ser implementados en el proyecto. Sin embargo, en la búsqueda del amplificador se encontró el módulo MAX98357A basado en la comunicación I2S, lo cual facilita la codificación en Micropython y también es capaz de proporcionar la potencia necesaria, además, gracias a la cantidad de documentación que hay disponible su implementación es bastante sencilla. Por lo anterior se escoge el módulo MAX98357A, el cual se muestra a continuación:


![Amplificador-de-Audio-MAX98357-I2S-3W-clase-D-1](https://user-images.githubusercontent.com/36159520/171502083-83404498-9c7c-46b6-8ae9-e57624e577f0.jpg)

El código realizado para la prueba del módulo se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.


### Almacenamiento externo

En un principio se considera el uso de un almacenamiento externo para el almacenamiento de los audio libros que serán reproducidos posteriormente por el AudioPlayer, por lo tanto se utiliza un módulo lector de memoria Micro SD card, el cual permite el acceso a una memoria mucro SD por medio de comunicación SPI (en el módulo las señales de control están claramente etiquetadas). El módulo incluye un chip MC74VHCT125A como circuito de conversión de voltaje lógico para comunicarse a 3.3V o 5V.

![modulo-lector-de-memoria-micro-sd-card](https://user-images.githubusercontent.com/36159520/171507938-6dfc81f7-b10e-4d83-a4d4-69c1d6d9b9d7.jpg)

El código realizado para la prueba del módulo se muestra en la sección PRUEBA DE MODULOS INDIVIDUALES.

### Alimentación

Se considera el módulo de alimentación Tp4056 USB que se muestra en la siguiente imagen.

![Modulo-Cargador-Batería-de-LiPo-1A-Micro-Usb-5V-1](https://user-images.githubusercontent.com/36159520/171523591-477ddf49-f5d3-4cf8-9464-0a1d59a610fb.jpg)

Como se observa cuenta una entrada USB micro A, con las salidas B- y B+ correspondientes a las conexiones de la batería y las salidas out- y out+ que se dirigen al sistema embebido para su respectiva alimentación. También, se hace uso de módulos reguladores de voltaje, estos son necesarios debido a que la batería usada tiene un voltaje de salida de 3.7V aproximadamente y los componentes mencionados anteriormente trabajan a 3.3V o a 5V, por lo que es necesario elevar o reducir el voltaje de salida de la batería según corresponda.

El módulo reductor de voltaje es el LM2596 que es presentado a continuación:

![LM2596-Reductor-de-voltaje-DC-DC](https://user-images.githubusercontent.com/36159520/171524264-5bb4aefd-01e5-4b9d-9129-bea265bf6695.jpg)

Finalmente el módulo elevador de voltaje usado es el XL6009E1:

![elevador_voltaje_dagoppi](https://user-images.githubusercontent.com/36159520/171524465-5d137cf3-7120-4432-ae12-6cc93e45bb20.jpg)

Los anteriores módulos fueron elegidos porque sus características son apropiadas para el proyecto y tienen gran disponibilidad en el mercado. Se agregó, además, un led a cada diferencia de potencial para evidenciar la correcta alimentación de los módulos 

### Módulo RS232

Este módulo es seleccionado e incorporado al diseño ya que el módulo ESP32 que se va a implementar en el sistema embebido es el siguiente:

![modulo-esp-wroom-32-esp32-wifi](https://user-images.githubusercontent.com/36159520/171522305-b8579198-1955-4647-af13-f5b7c0e32c3b.jpg)

Como se observa, no es el módulo convencional que tiene ya dispuestos los pines correspondientes para su respectiva programación, dado este inconveniente surge la necesidad de encontrar el módulo capaz de realizar la conexión con la ESP32 para incorporar el respectivo código y así poder programar el módulo ESP32, para esto se selecciona el módulo conversor USB a serial RS232 mostrado a continuación:

![rs232](https://user-images.githubusercontent.com/36159520/171522733-846b1c8e-6ebc-4e48-a032-1dcc16e17c52.png)


# Desarrollo del Proyecto

## Prueba de los módulos individuales
A continuación, se presenta los códigos y métodos usados para las pruebas de funcionamiento individuales de cada uno de los módulos antes del montaje completo del proyecto y así garantizar el correcto funcionamiento de cada uno de ellos.

### Amplificador MAX98357A (I2S)
Debatiblemente, el módulo más importante para el desarrollo del proyecto es el módulo de audio. Como se estableció previamente, esta tarea va a ser desarrollada por el Amplificador Max98357a mediante el protocolo I2S. A continuación se explica detalladamente la estructura del código desarrollado para implementar este módulo. El código completo se puede encontrar en este mismo repositorio, con el nombre de [i2s_audio.py](https://github.com/alejandromz/AudioPlayer-ESP32/blob/main/test%20code/i2s_audio.py).

Para que se pueda hacer funcionar este modulo se requieren instalar los paquetes _I2S_ y _Pin_. Adicionalmente para este ejemplo se importa una sección del paquete _time_.
```python
from machine import I2S
from machine import Pin
from time import sleep_ms
```

A continuación se deben definir los pines de la ESP32 a los cuales se va a conectar el modulo. Inicialmente esta conexión de pines se puede realizar en cualquier pin GPIO de la tarjeta. En los comentarios del código se hacen explícitos los nombres de los pines que se tienen impresos en el modulo.

```python
bck_pin = Pin(22)   # Pin BCLK
ws_pin = Pin(21)    # Pin LRC
sdout_pin = Pin(23) # Pin Din
```

Es importante aclarar que el módulo tiene otros cuarto pines: dos de alimentación y dos llamados SD y Gain. En este ejemplo, los pines SD se dejan libres ya que no se requiere un valor particular de ganancia y se quiere manejar un sonido mono. Habiendo aclarado esto, el siguiente paso es crear una instancia de la clase I2S llamada _audio\_out_. Para crear esta instancia se requiere definir los Pines, el modo (entrada o salida), el tamaño de la muestra en bits, el formato del audio (estéreo o mono), la frecuencia de muestreo en Hertz, y la longitud interna del buffer (bytes). 

```python
audio_out = I2S(1,                                 
                sck=bck_pin, ws=ws_pin, sd=sdout_pin,
                mode=I2S.TX, 
                bits=16,
                format=I2S.MONO,
                rate=16000,
                ibuf=2000)
```

Por último, simplemente se define una cadena de bits arbitraria que se manda repetidamente a la salida I2S mediante el método _write_. El resultado de esto es un tono intermitente en el parlante conectado al amplificador.

```python             
samples = bytearray([1,0,1,0,0,0,1,1,1,1,0,1,1,0]*100)

while True:
    num_bytes_written = audio_out.write(samples)
    sleep_ms(100)
```


### Lector de tarjeta MicroSD
A continuación, se desarrolló el código para poder manejar el módulo micro SD, es decir, para poder tener acceso a sus archivos y que la ESP32 lo reconociera como parte de su almacenamiento interno. El código completo se puede encontrar en este mismo repositorio, con el nombre de [mainSD.py](https://github.com/alejandromz/AudioPlayer-ESP32/blob/main/test%20code/mainSD.py)

> Para el desarrollo de este ejemplo y para garantizar el correcto funcionamiento de este modulo es indispensable tener acceso a la clase SDCard. Esta no se encuentra actualmente en los paquetes importados, sino que se obtuvo directamente del [Github Oficial de Micropython](https://github.com/micropython/micropython/tree/master/drivers) y se puede encontrar allí directamente o en este mismo repositorio con el nombre [sdcard.py](https://github.com/alejandromz/AudioPlayer-ESP32/blob/main/test%20code/sdcard.py).

A continuación se va a realizar una explicación detallada del código que se desarrolló. En términos de paquetes, para manejar el módulo micro SD se requiere importar los paquetes _os_, _SoftSPI_ y _Pin_.

```python
import os
from machine import Pin, SoftSPI
from sdcard import SDCard
```

A continuación se deben definir los pines de la ESP32 a los cuales se va a conectar el modulo y se crea la instancia de la clase SDCard. Inicialmente esta conexión de pines se puede realizar en cualquier pin GPIO de la tarjeta. Los nombres que se tienen en el programa son los mismos que se tienen impresos en el modulo al lado de cada pin, aclarando que el _Pin(27)_ es el llamado CS en el modulo.

```python
spisd = SoftSPI(-1,
                miso=Pin(13),
                mosi=Pin(12),
                sck=Pin(14))
sd = SDCard(spisd, Pin(27))
```

Teniendo esta instancia asociada al modulo físico ya se puede asociar este almacenamiento con el almacenamiento interno de la ESP32. Esto se logra mediante el método _VfsFat_ y se asocia a un directorio llamado /sd mediante el método _mount_. Ejecutando el código se va a visualiza el almacenamiento interno de la ESP32 antes y despúes de asociar la tarjeta SD y además se muestran los archivos dentro der la misma.

```python
print('Directory: {}'.format(os.listdir()))
vfs=os.VfsFat(sd)
os.mount(vfs, '/sd')
print('Directory: {}'.format(os.listdir()))
os.chdir('sd')
print('Directory SD: {}'.format(os.listdir()))
```


### Joystick
Las conexiones correspondientes se pueden visualizar en el propio código hacia la ESP32 para realizar la respectiva prueba, el código usado es el siguiente:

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

Esto con el fin de visualizar en el panel de ejecución los valores arrojados de cada pin en el eje X y el eje Y, a su vez del valor correspondiente a el pin del botón sw, el cual tendrá un valor de 1 (uno) al no oprimirlo y un valor de 0 (cero) al oprimirlo. Con respecto a los valores de los ejes X y Y se espera observar que valores sean los que se ven nombrados como PinDig en la siguiente imagen al mover el Joystick hacia las direcciones indicadas.

![pindig](https://user-images.githubusercontent.com/36159520/171506510-b0ed2d72-1b74-420d-9f19-7df3282c9f28.png)



### Display LCD (I2C)
El código usado para la realización del test de la pantalla LCD se muestra en el siguiente código donde también se puede observar los pines usados para la conexión de este módulo, nuevamente considere que se hace la importación de los archivos lcd_api.py y i2c_lcd.py anexos también en la carpeta de test en los códigos.

```python
from time import sleep_ms, ticks_ms
from machine import I2C, Pin
from i2c_lcd import I2cLcd

DEFAULT_I2C_ADDR = 0X27

i2c=I2C(scl=Pin(22), sda=Pin(21), freq=400000)
lcd = I2cLcd(i2c, DEFAULT_I2C_ADDR,2,16)
```
Donde puede realizar las pruebas con el siguiente comando: 

```python
lcd.putstr('hello world')
```
Se espera a que el texto (hello world) sea mostrado en la pantalla del display LCD.

## Integración del Software

### Menú a partir de joystick y LCD.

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

### Menú a partir de joystick, LCD y tarjeta micro SD.
```python
from time import sleep_ms, ticks_ms
from machine import I2C, Pin
from i2c_lcd import I2cLcd
from machine import Pin, ADC, SoftSPI
from time import sleep_ms
from sdcard import SDCard
import os

x = ADC(Pin(34))
y = ADC(Pin(35))

x.atten(ADC.ATTN_11DB)
y.atten(ADC.ATTN_11DB)

sw = Pin(26, Pin.IN, Pin.PULL_UP)

DEFAULT_I2C_ADDR = 0X27

i2c=I2C(scl=Pin(22), sda=Pin(21), freq=400000)
lcd = I2cLcd(i2c, DEFAULT_I2C_ADDR,2,16)

spisd = SoftSPI(-1,
                miso=Pin(13),
                mosi=Pin(12),
                sck=Pin(14))
sd = SDCard(spisd, Pin(27))

vfs=os.VfsFat(sd)
os.mount(vfs, '/sd')
owd = os.getcwd()
old_dir=owd
## os.chdir('sd')

threshold = 500
directorio = os.listdir()
## directorio.append('Return')
directorio_dsp = [st[0:12] for st in directorio]
pos = 0

lcd.clear()
lcd.putstr('{}\n{}'.format(directorio_dsp[pos],directorio_dsp[pos+1]))
print(owd)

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
    
    if sw.value()==0:
        if directorio[pos] == 'Return':
            try:
                lst = old_dir.split('/')
                print(lst[0:-2])
                old_dir=''
                
                if len(lst) > 2:
                    for item in lst[0:-2]:
                        ## print(item)
                        if item != '':
                            old_dir=old_dir+'/'+item
                else:
                    old_dir=owd
                print(old_dir)
            except:
                print('Error')
                
            os.chdir(old_dir)
            directorio = os.listdir()
            directorio.append('Return')
            directorio_dsp = [st[0:12] for st in directorio]
            pos = 0
        else:
            try:
                os.chdir(directorio[pos])
                old_dir=old_dir+directorio[pos]+'/'
                print(old_dir)
                directorio = os.listdir()
                directorio.append('Return')
                directorio_dsp = [st[0:12] for st in directorio]
                pos = 0
            except:
                print('No es un directorio.')
    
    lcd.clear()
    if pos == len(directorio)-1:
        lcd.putstr('{}\n>{}'.format(directorio_dsp[pos-1],directorio_dsp[pos]))
    else:
        lcd.putstr('>{}\n{}'.format(directorio_dsp[pos],directorio_dsp[pos+1]))
    sleep_ms(300)
```

### Reproducir archivo de audio de tarjeta micro SD
El propósito de integrar el código del modulo micro SD y el amplificador de audio es poder reproducir algo más que tonos; se quiere reproducir archivos de audio previamente subidos al almacenamiento de la tarjeta. Las explicaciones de las partes del código que fueron reutilizadas de las pruebas individuales se van a obviar y el código completo se puede encontrar en [int_SD_Aud.py](https://github.com/alejandromz/AudioPlayer-ESP32/blob/main/test%20code/int_SD_Aud.py).

```python
from machine import I2S
from machine import Pin
from time import sleep_ms
import os
from machine import Pin, SoftSPI
from sdcard import SDCard

spisd = SoftSPI(-1,
                miso=Pin(13),
                mosi=Pin(12),
                sck=Pin(14))
sd = SDCard(spisd, Pin(27))

vfs=os.VfsFat(sd)
os.mount(vfs, '/sd')

bck_pin = Pin(22)   # Pin BCLK
ws_pin = Pin(21)    # Pin LRC
sdout_pin = Pin(23) # Pin Din

audio_out = I2S(1,
                sck=bck_pin, ws=ws_pin, sd=sdout_pin,
                mode=I2S.TX,
                bits=16,
                format=I2S.MONO,
                rate=16000,
                ibuf=2000)
```
Es importante aclarar que en este código todavía no es posible elegir el archivo de audio mediante ninguna interfaz, por lo que el nombre del archivo que se quiere reproducir y su ubicación dentro de la memoria deben ser determinadas previamente. A continuación se puede ver como se almacena el nombre del archivo en la variable _WAV\_FILE_, se determina la ubicación del mismo y se extraen sus datos a la variable _wav_.
```python
WAV_FILE = 'taunt-16k-16bits-mono-12db.wav'
wav_file = '/sd/{}'.format(WAV_FILE)
wav = open(wav_file,'rb')
```

A continuación, se determina el tamaño (en bytes) del archivo de audio mediante el método _seek_  y se establece la posición inicial de lectura del archivo en el byte 44, ya que los bytes previos a este son el header del archivo de audio.

```python 
wav_len = wav.seek(0, 2)
print(wav_len)
pos = wav.seek(44)
```

A continuación se crea un arreglo de 1024 bytes, que son los que se van a enviar como buffer a la interfaz I2S en cada iteración del loop. Sin embargo, para poder mejorar la eficiencia del manejo de memoria, no se va a editar directamente este arreglo de bytes sino que se va a editar mediante un memoryview. Esta implementación permite tener la opción de pausar el audio en futuras mejoras del código.

```python 
wav_samples = bytearray(1024)
wav_samples_mv = memoryview(wav_samples)
```

Por último, se hace un loop que se va a repetir mientras que la posición en la que estamos leyendo el archivo de audio sea menor a la longitud del mismo. Dentro de este loop simplemente vamos a pasar el buffer mencionado previamente a la interfaz I2S y actualizar la posición dentro del archivo para que los próximos 1024 bytes sean cargados en el arreglo (mediante el memoryview). 

```python
while  pos < wav_len:
    num_written = audio_out.write(wav_samples_mv)
    pos += num_written
    wav.seek(pos)
    wav.readinto(wav_samples_mv)
    
print("Fin del audio.")
```
Por último, se imprime en la terminal un mensaje para confirmar que se llega al final del archivo de audio.

## Desarrollo de la placa en KiKad

En esta sección se encuentra el diseño del sistema embebido por medio del programa de diseño de PCBs Kicad. En la siguiente imagen se puede observar el diseño final del esquemático donde se especifican todas las conexiones.

### Esquemático

![image](https://user-images.githubusercontent.com/37418752/169318775-b1c75b93-2909-46ce-99ac-f21472453197.png)

Es importante aclarar que la imagen anterior no muestra el posicionamiento final de los módulos, por ende se utilizaron etiquetas y recuadros para diferenciar cada uno. En la izquierda se observa la ESP32 junto con las resistencias, condensadores y botones necesarios para el encendido y apagado. En el medio y la derecha se muestran los módulos descritos en la sección HARDWARE. 

### PCB

En el diseño de la PCB fue necesario realizar el diseño de las huellas de cada uno de los elementos a excepción de los leds, los capacitores y resistencias y la ESP32, luego de la integración de los módulos en una placa de 10cmx10cm con sus debidas conexiones y diseño de los caminos se obtiene el siguiente resultado

![huellaPCB](https://user-images.githubusercontent.com/36159520/171525208-4f95be36-1f56-4dc2-93c3-b43a72ad7987.png)

para un mejor entendimiento se muestra su modelación en 3D:

![pcb3d2](https://user-images.githubusercontent.com/36159520/171525205-25b2a018-44cd-4bdd-8be8-0091e125b651.png)
![pcb3d](https://user-images.githubusercontent.com/36159520/171525207-1c8b5fcc-8e6e-4030-9103-8cac2d4e70fb.png)



## Diseño de la carcasa


https://user-images.githubusercontent.com/36159520/172003907-d0420cda-4bd2-4e8f-95f6-d5313365a377.mp4


```**# ## ### **```