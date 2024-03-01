# Dia 1

## Preparativos del día

Una vez hemos realizado los preparativos que indiqué en la [introducción](Introduccion), vamos a editar el archivo `MakeAdv.bat` que hemos copiado a la raíz del proyecto tal que así:

```batch
@echo off  &SETLOCAL

REM ---- Configuration variables 

REM Name of the game
SET GAME=CronicasDeArkoland_dia1
REM This name will be used as:
REM   - The file to compile will be test.cyd with this example
REM   - The name of the TAP file or +3 disk image

REM Target for the compiler (48k, 128k for TAP, plus3 for DSK)
SET TARGET=48k

REM Number of lines used on SCR files at compressing
SET IMGLINES=192

REM Loading screen
SET LOAD_SCR=%~dp0\IMAGES\000.scr

REM ---------------------------------
```

De momento, vamos a poner como máquina objetivo el Spectrum de 48k, y le cambiamos el nombre al proyecto por `CronicasDeArkoland_dia1`. Con ello nos creamos el archivo `CronicasDeArkoland_dia1.cyd` para empezar a trabajar.

## Pantalla de presentación

Vamos a crear una pantalla de presentación, indicando el título del juego y el autor dentro de un rectángulo:

```
[[
    #Inicio
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 6
]]
[[REPCHAR 42,42]]
*[[TAB 40]]*
*[[TAB 10 : INK 5]]CRONICAS DE ARKOLAND[[INK 6 : TAB 10]]*
*[[TAB 40]]*
*[[TAB 11 : INK 7]]de Javier San José[[INK 6 : TAB 11]]*
*[[TAB 40]]*
[[REPCHAR 42,42]]

[[TAB 3]]Publicado en CAAD, del num. 1 al 10.



[[TAB 6]]Transcripción por Tranqui69

[[TAB 8]]Adaptación por Cronomantic

[[TAB 5]]Hecho con ChooseYourDestiny v0.6


[[CENTER : WAITKEY]]
```

Con esto tenemos una pantalla de presentación aceptable:

![Image1](images/dia001_01.png)

 Estoy usando el nuevo comando `REPCHAR` para imprimir un carácter de forma repetida, con lo que nos ahorramos memoria para crear el marco. El comando `TAB n` es un `REPCHAR 32, n`, pero ocupa un byte menos y ahorra un pelín de memoria.

 En blanco queda un poco soso, voy a darle colores:

 ```
[[
    #Inicio
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 6
]]
[[REPCHAR 42,42]]
*[[TAB 40]]*
*[[TAB 10 : INK 5]]CRONICAS DE Arkoland[[INK 6 : TAB 10]]*
*[[TAB 40]]*
*[[TAB 11 : INK 7]]de Javier San José[[INK 6 : TAB 11]]*
*[[TAB 40]]*
[[REPCHAR 42,42]]
[[INK 7]]
[[TAB 3]]Publicado en CAAD, del num. 1 al 10.



[[TAB 6]]Transcripción por [[INK 2]]Tranqui69[[INK 7]]

[[TAB 8]]Adaptación por [[INK 4]]Cronomantic[[INK 7]]

[[TAB 5]]Hecho con [[INK 5]]ChooseYourDestiny v0.6[[INK 7]]


[[CENTER : WAITKEY]]

```

Y parece que tenemos choque de atributos:

![Image2](images/dia001_02.png)

¿Qué sería del Spectrum sin "Colour Clash"? Vamos a arreglarlo poniendo el cambio de tinta detrás de los tabuladores:

```
[[
    #Inicio
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 6
]]
[[REPCHAR 42,42]]
*[[TAB 40]]*
*[[TAB 10 : INK 5]]CRONICAS DE Arkoland[[TAB 10: INK 6]]*
*[[TAB 40]]*
*[[TAB 11 : INK 7]]de Javier San José[[TAB 11: INK 6]]*
*[[TAB 40]]*
[[REPCHAR 42,42]]
[[INK 7]]
[[TAB 3]]Publicado en CAAD, del num. 1 al 10.



[[TAB 6]]Transcripción por [[INK 2]]Tranqui69[[INK 7]]

[[TAB 8]]Adaptación por [[INK 4]]Cronomantic[[INK 7]]

[[TAB 5]]Hecho con [[INK 5]]ChooseYourDestiny v0.6[[INK 7]]


[[CENTER : WAITKEY]]
```

Así ya queda arreglado:

![Image3](images/dia001_03.png)

Con esto ya tenemos una pantalla de presentación bastante apañadita. Antes de pasar a lo siguiente, vamos a copiar el contenido del fichero `CronicasDeArkoland_dia1.cyd` al fichero `CronicasDeArkoland.cyd`. Dentro de éste último iremos guardando nuestros progresos y será el fichero con la aventura definitiva.

## Las instrucciones

Ahora vamos a dar una serie de instrucciones simples "in game", porque todos sabemos que la gente se lee los manuales de los juegos... Sarcasmo aparte, el librojuego tiene unas instrucciones simples que debemos indicar para saber el funcionamiento. De momento, vamos a indicar las teclas:

```
[[
    #Inicio
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 6
]]
[[REPCHAR 42,42]]
*[[TAB 40]]*
*[[TAB 10 : INK 5]]CRONICAS DE Arkoland[[TAB 10: INK 6]]*
*[[TAB 40]]*
*[[TAB 11 : INK 7]]de Javier San José[[TAB 11: INK 6]]*
*[[TAB 40]]*
[[REPCHAR 42,42]]
[[INK 7]]
[[TAB 3]]Publicado en CAAD, del num. 1 al 10.



[[TAB 6]]Transcripción por [[INK 2]]Tranqui69[[INK 7]]

[[TAB 8]]Adaptación por [[INK 4]]Cronomantic[[INK 7]]

[[TAB 5]]Hecho con [[INK 5]]ChooseYourDestiny v0.6[[INK 7]]



[[TAB 3]]Pulsa [[INK 6]]ENTER [[INK 7]]o [[INK 6]]SPACE [[INK 7]]para continuar.
[[  
    CENTER
    WAITKEY
    CLEAR
    TAB 12
    INK 5]]INSTRUCCIONES[[INK 7]]

- Pulsa [[INK 6]]ENTER [[INK 7]]o [[INK 6]]SPACE [[INK 7]]para avanzar el texto o confirmar una selección.

- Pulsa [[INK 6]]Q [[INK 7]]o [[INK 6]]A [[INK 7]]para seleccionar una opción cuando se presente una decisión.

[[CENTER : WAITKEY]]
```

En la pantalla anterior he puesto una indicación de las teclas a pulsar para avanzar. Y en l siguiente pongo ya todas las teclas empleadas, que no son muchas:

![Image4](images/dia001_04.png)

Ahora vamos a detallar un poco el sistema de juego. A lo largo de las entregas, Javier añade detalles al funcionamiento del librojuego, con lo que esta sección puede ir cambiando.

Ahora voy a hacer un menú, ya que los jugadores que ya se sepan esto querrán saltárselo para entrar en faena, con lo que vamos a darles la posibilidad de hacerlo:

```
[[
    #Inicio
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 6
]]
[[REPCHAR 42,42]]
*[[TAB 40]]*
*[[TAB 10 : INK 5]]CRONICAS DE Arkoland[[TAB 10: INK 6]]*
*[[TAB 40]]*
*[[TAB 11 : INK 7]]de Javier San José[[TAB 11: INK 6]]*
*[[TAB 40]]*
[[REPCHAR 42,42]]
[[INK 7]]
[[TAB 3]]Publicado en CAAD, del num. 1 al 10.



[[TAB 6]]Transcripción por [[INK 2]]Tranqui69[[INK 7]]

[[TAB 8]]Adaptación por [[INK 4]]Cronomantic[[INK 7]]

[[TAB 5]]Hecho con [[INK 5]]ChooseYourDestiny v0.6[[INK 7]]



[[TAB 3]]Pulsa [[INK 6]]ENTER [[INK 7]]o [[INK 6]]SPACE [[INK 7]]para continuar.
[[  
    CENTER
    WAITKEY
    CLEAR
    TAB 12
    INK 5]]INSTRUCCIONES[[INK 7]]

- Pulsa [[INK 6]]ENTER [[INK 7]]o [[INK 6]]SPACE [[INK 7]]para avanzar el texto o confirmar una selección.

- Pulsa [[INK 6]]Q [[INK 7]]o [[INK 6]]A [[INK 7]]para seleccionar una opción cuando se presente una decisión.

[[TAB 18]]***

Ahora se detallará el sistema de juego. ¿Deseas leerlo antes?

[[TAB 4: OPTION GOTO LeerManual :INK 4]]Sí.[[INK 7]]

[[TAB 4: OPTION GOTO SaltarManual :INK 2]]No.[[INK 7]]

(Es recomendable leérselo si juegas por primera vez)
[[CHOOSE]]
[[  #LeerManual
    #SaltarManual
    CENTER : WAITKEY]]
```

Pues ha quedado apañadete:

![Image5](images/dia001_05.png)

Las etiquetas, de momento, van al mismo sitio. Vamos ahora a detallar el funcionamiento del juego. El texto lo vamos a adaptar un poco ya que el jugador no tirará dados... lo hará **CYD**, así que lo de las tiradas de dados no contará de vista al jugador. Pero antes...

## Divide y vencerás

De nuevo, vamos a copiar el contenido del fichero `CronicasDeArkoland_dia1.cyd` al fichero `CronicasDeArkoland.cyd`, sustituyendo todo. Y vamos a crear un nuevo fichero para el siguiente día llamado `CronicasDeArkoland_dia2.cyd` dejando sólo la cabecera:

```
[[
    /* Cabecera genérica*/
    PAGEPAUSE 1
    BORDER 0
    BRIGHT 1
    FLASH 0
    PAPER 0
    CLEAR
    INK 7
]]
[[CENTER : WAITKEY]]
```

Nuestra aventura se está alargando, y para evitar copiar todo en el fuente en estos documentos y, de paso, tragarnos partes que ya hemos probado a la hora de escribirla, vamos a aplicar una técnica de desarrollo de software (y aplicable en muchos otros ámbitos), llamada **divide y vencerás**, que consiste en dividir un problema a resolver en varios problemas más pequeños e ir resolviéndolos poco a poco.

En nuestro caso, como ya tenemos la presentación y las teclas hechas, vamos a guardarlas y empezamos de cero para el texto de las intrucciones. Luego consolidaremos todo a final.

Y con esto, acabamos la jornada número 1, no sin antes cambiar Arkaland por Arkoland... :scream:
