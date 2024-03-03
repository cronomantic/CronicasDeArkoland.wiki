# Dia 3

## Preparativos del día

Vamos a editar el archivo `MakeAdv.bat` de nuevo, pero cambiando al día 3, como siempre:

```batch
@echo off  &SETLOCAL

REM ---- Configuration variables 

REM Name of the game
SET GAME=CronicasDeArkoland_dia3
REM This name will be used as:
REM   - The file to compile will be test.cyd with this example
REM   - The name of the TAP file or +3 disk image

```

## Dichosa rejilla...

Ahora me voy a enfrentar al peor enemigo de este libro-juego hasta el momento, el que me ha impedido hacer las instrucciones antes. Señoras y señores, ante ustedes... **¡LA REJILLA!**

![Image1](images/dia003_01.jpg)

:anguished::scream::cold_sweat::fearful:

Esta figura representa las diferentes zonas del cuerpo del protagonista y los enemigos que pueden recibir impactos, y cada una tiene un nivel de resistencia diferente. Dentro de cada casilla se tienen que representar los correspondiente valores. Y tenemos que mostrarla... varias veces. Esto es un problema.

Mi primera idea fue hacerlo directamente con gráficos, pero tendría que hacer los gráficos desde ya mismo. Además quiero, como reto, ver si se puede meter el libro-juego en 48k sin meter muchos gráficos, con lo que hacer este dibujo para diferentes posiciones según las circunstancias es, francamente, un palo.

Pero dispongo de una alternativa. Usar caracteres propios para construir esta rejilla de forma programática. De hecho todos los ordenadores suelen tener en su juego de caracteres algunos de ellos dedicados a dibujar "cajitas" y marcos. El juego de caracteres por defecto de **CYD** no dispone de ellos, así que los tendremos que meter a mano nosotros. 

Para esta tarea vamos a necesitar **ZxPaintbrush**. Hay una copia incluida en la carpeta `Utiles`. También necesitaremos la fuente por defecto que se encuentra en `ChooseYourDestiny\default_charset.chr`. La copiaremos al directorio superior, donde tenemos `MakeAdv.bat`, y la renombraremos como `charset.chr`. Después, abrimos el fichero con ZxPaintbrush y comenzamos a dibujar algo así:

![Image2](images/dia003_02.png)

Son todas las posibles formas que necesitaremos para recrear la rejilla en forma de caracteres. Además, para estar ajustados con el tamaño del texto, estos caracteres tendrán tamaño 6x8. Fíjate que dejo las dos últimas columnas de píxeles vacíos. Los caracteres que he añadido son los que van del 144 al 154.

Ahora necesitamos convertirlos a un formato que pueda digerir el compilador. Para ello hacemos uso de la herramienta cyd_char_conv, que se encuentra en `\ChooseYourDestiny\dist\cyd_chr_conv.cmd`. Esta herramienta es por línea de comandos, con lo que nos tocará abrir una ventana de *Símbolo de Sistema* en el directorio del proyecto. Si ejecutamos este comando `.\ChooseYourDestiny\dist\cyd_chr_conv.cmd --help`, podemos ver las opciones.

![Image3](images/dia003_03.png)

Para hacer la conversión, vamos a usarlo así: 

```batch
.\ChooseYourDestiny\dist\cyd_chr_conv.cmd -w 6 charset.chr charset.json
```

Con el parámetro -w, le indicamos el ancho que van a tener los caracteres, que en nuestro caso son 6. Con esto, ya tenemos el fichero `charset.json` que le tendríamos que pasar al compilador. Afortunadamente `MakeAdv.bat` hará este trabajo por nosotros, ya que si encuentra el fichero `charset.json`, lo usará automáticamente.

Vamos a probarlo usando el comando `CHAR`, que imprime el caracter con el número indicado. Sabiendo que los caracteres que añadimos empiezan a partir del 144, vamos a generar la primera fila:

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
]][[CHAR 148 : CHAR 145 : CHAR 145 : CHAR 152 : CHAR 145 : CHAR 145 : CHAR 152 : CHAR 145 : CHAR 145 : CHAR 149]]
[[CENTER : WAITKEY]]
```
Esto pinta bien...

![Image4](images/dia003_04.png)

Ahora vamos a completar la rejilla:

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
]][[CHAR 148 : CHAR 145 : CHAR 145 : CHAR 152 : CHAR 145 : CHAR 145 : CHAR 152 : CHAR 145 : CHAR 145 : CHAR 149]]
[[CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144]]
[[CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151]]
[[CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144]]
[[CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151]]
[[CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144]]
[[CHAR 146 : CHAR 145 : CHAR 145 : CHAR 153 : CHAR 145 : CHAR 145 : CHAR 153 : CHAR 145 : CHAR 145 : CHAR 147]]
[[CENTER : WAITKEY]]
```

Y la cosa funciona :grin::

![Image5](images/dia003_05.png)

Ahora lo retoco para que se parezca al dibujo:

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
]][[CHAR 32 : CHAR 32 : CHAR 32 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 149 : CHAR 32 : CHAR 32 : CHAR 32]]
[[CHAR 32 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 32]]
[[CHAR 148 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 149]]
[[CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144]]
[[CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151]]
[[CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144]]
[[CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147 : CHAR 32 : CHAR 32 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147]]
[[CENTER : WAITKEY]]
```

Y ya lo tenemos:

![Image6](images/dia003_06.png)

Algún avispado notará que ya no necesitamos los caracteres 152 y 153 en esta figura, con lo que podríamos eliminarlos. Sin embargo, no hacen daño y han servido para ilustrar cómo recreamos la figura. Los dejaré por si los necesitamos para cualquier otra cosa.

## Colocando la rejilla

Ahora tenemos otro problema: colocar la rejilla donde queramos en la pantalla... La respuesta simple sería "usa `AT`", pero hay que tener en cuenta que ese `AT` tiene que tomar sus parámetros de variables, y no se puede... de momento. Lo bueno de estos ejercicios es que permite identificar carencias del motor, aunque esto ya lo tenía planificado desde la versión anterior. Durante la realización de esta entrada ya lo he implementado y lo teneis disponible en la **versión 0.6.1**.


Vamos a la faena.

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
]][[
    DECLARE 11 AS filaRejilla
    DECLARE 12 AS columnaRejilla

    SET columnaRejilla TO 10
    SET filaRejilla TO 4

    AT @columnaRejilla, @filaRejilla : CHAR 32 : CHAR 32 : CHAR 32 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 149 : CHAR 32 : CHAR 32 : CHAR 32
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 32 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 32
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 149
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    SET filaRejilla TO @filaRejilla + 1
    AT @columnaRejilla, @filaRejilla : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147 : CHAR 32 : CHAR 32 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147
]][[CENTER : WAITKEY]]
```

Ahora podemos colocar la rejilla donde queramos:

![Image7](images/dia003_07.png)

Y ahora pondré las sumas de posición directamente sobre los `AT`. Además, voy a declarar unas variables para los valores de cada celda de la rejilla y los colocaremos adecuadamente:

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
]][[

    DECLARE 11 AS rejillaCabeza
    DECLARE 12 AS rejillaBrazoIzq
    DECLARE 13 AS rejillaBrazoDer
    DECLARE 14 AS rejillaPiernaIzq
    DECLARE 15 AS rejillaPiernaDer
    DECLARE 16 AS rejillaCuerpo

    DECLARE 17 AS filaRejilla
    DECLARE 18 AS columnaRejilla

    SET columnaRejilla TO 10
    SET filaRejilla TO 4

    AT @columnaRejilla, @filaRejilla : CHAR 32 : CHAR 32 : CHAR 32 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 149 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 1 : CHAR 32 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 2 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 149
    AT @columnaRejilla, @filaRejilla + 3 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    AT @columnaRejilla, @filaRejilla + 4 : CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151
    AT @columnaRejilla, @filaRejilla + 5 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    AT @columnaRejilla, @filaRejilla + 6 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147 : CHAR 32 : CHAR 32 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147
    AT @columnaRejilla + 3, @filaRejilla + 1 : PRINT @rejillaCabeza
    AT @columnaRejilla + 1, @filaRejilla + 3 : PRINT @rejillaBrazoIzq
    AT @columnaRejilla + 5, @filaRejilla + 3 : PRINT @rejillaBrazoDer
    AT @columnaRejilla + 1, @filaRejilla + 5 : PRINT @rejillaPiernaIzq
    AT @columnaRejilla + 5, @filaRejilla + 5 : PRINT @rejillaPiernaDer
    AT @columnaRejilla + 3, @filaRejilla + 3 : PRINT @rejillaCuerpo

]][[CENTER : WAITKEY]]
```

El resultado... no es el adecuado :grimacing::

![Image8](images/dia003_08.png)

Debido a que `AT` actúa sobre una resolución de 8x8 píxeles, y la rejilla usa una resolución de 6x8, no nos cuadra exactamente. Una posible solución sería rehacer la rejilla para que tuviese una resolución 8x8. El problema es que tocará editar las anchuras de los caracteres correspondientes en el fichero `charset.json`. De momento, me guardaré esta opción en la recámara.

Otra posible solución es hacer la impresión de las variables directamente cuando estamos dibujando la rejilla. Además, para esto voy a empezar a usar una subrutina:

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
]][[
    
    DECLARE 11 AS rejillaCabeza
    DECLARE 12 AS rejillaBrazoIzq
    DECLARE 13 AS rejillaBrazoDer
    DECLARE 14 AS rejillaPiernaIzq
    DECLARE 15 AS rejillaPiernaDer
    DECLARE 16 AS rejillaCuerpo

    DECLARE 17 AS filaRejilla
    DECLARE 18 AS columnaRejilla
    DECLARE 19 AS valorCasillaRejilla

    SET columnaRejilla TO 10
    SET filaRejilla TO 4

    AT @columnaRejilla, @filaRejilla
    CHAR 32 : CHAR 32 : CHAR 32 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 149 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 1
    CHAR 32 : CHAR 32 : CHAR 32 : CHAR 144 : SET valorCasillaRejilla TO @rejillaCabeza : GOSUB imprimeValorCasillaRejilla : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 2
    CHAR 148 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 149
    AT @columnaRejilla, @filaRejilla + 3
    CHAR 144 : SET valorCasillaRejilla TO @rejillaBrazoIzq : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : SET valorCasillaRejilla TO @rejillaCabeza : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : SET valorCasillaRejilla TO @rejillaBrazoDer : GOSUB imprimeValorCasillaRejilla : CHAR 144
    AT @columnaRejilla, @filaRejilla + 4
    CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151
    AT @columnaRejilla, @filaRejilla + 5
    CHAR 144 : SET valorCasillaRejilla TO @rejillaPiernaIzq : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    SET valorCasillaRejilla TO @rejillaPiernaDer : GOSUB imprimeValorCasillaRejilla : CHAR 144
    AT @columnaRejilla, @filaRejilla + 6
    CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147 : CHAR 32 : CHAR 32 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147

]][[CENTER : WAITKEY : END

    /* Subrutina imprimeValorCasillaRejilla */
    #imprimeValorCasillaRejilla
    IF @valorCasillaRejilla < 100 THEN GOTO imprimeValorCasillaRejillaDecenas
    PRINT 99 : RETURN
    #imprimeValorCasillaRejillaDecenas
    IF @valorCasillaRejilla < 10 THEN GOTO imprimeValorCasillaRejillaUnidades
    PRINT @valorCasillaRejilla : RETURN
    #imprimeValorCasillaRejillaUnidades
    CHAR 32 : PRINT @valorCasillaRejilla : RETURN
    /**********************************/
]]
```

Lo que estoy haciendo es que cada vez que se tiene que imprimir una casilla, vamos a guardar su valor en la variable `valorCasillaRejilla`, para luego llamar a la subrutina `imprimeValorCasillaRejilla`. Si se examina su código, podemos ver que:

- Si el valor de la variable es mayor o igual que 100, imprimimos 99 ya que no nos caben más de 2 dígitos en la casilla.
- Si es mayor que 10, lo imprimimos directamente ya que son dos dígitos.
- Nos queda con un solo dígito, en cuyo caso lo imprimimos con un espacio delante

¡Ahora sí! :clap::clap::clap:

![Image9](images/dia003_09.png)

Para dejarlo ya finiquitado, vamos a hacer el dibujado de la rejilla también como una subrutina:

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
]][[
    
    DECLARE 11 AS rejillaCabeza
    DECLARE 12 AS rejillaBrazoIzq
    DECLARE 13 AS rejillaBrazoDer
    DECLARE 14 AS rejillaPiernaIzq
    DECLARE 15 AS rejillaPiernaDer
    DECLARE 16 AS rejillaCuerpo

    DECLARE 17 AS filaRejilla
    DECLARE 18 AS columnaRejilla
    DECLARE 19 AS valorCasillaRejilla

    SET columnaRejilla TO 10
    SET filaRejilla TO 4

    GOSUB imprimeRejilla

]][[CENTER : WAITKEY : END

    /* Subrutina imprimeRejilla */
    #imprimeRejilla
    AT @columnaRejilla, @filaRejilla
    CHAR 32 : CHAR 32 : CHAR 32 : CHAR 148 : CHAR 145 : CHAR 145 : CHAR 149 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 1
    CHAR 32 : CHAR 32 : CHAR 32 : CHAR 144 : SET valorCasillaRejilla TO @rejillaCabeza : GOSUB imprimeValorCasillaRejilla : CHAR 144 : CHAR 32 : CHAR 32 : CHAR 32
    AT @columnaRejilla, @filaRejilla + 2
    CHAR 148 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 149
    AT @columnaRejilla, @filaRejilla + 3
    CHAR 144 : SET valorCasillaRejilla TO @rejillaBrazoIzq : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : SET valorCasillaRejilla TO @rejillaCabeza : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : SET valorCasillaRejilla TO @rejillaBrazoDer : GOSUB imprimeValorCasillaRejilla : CHAR 144
    AT @columnaRejilla, @filaRejilla + 4
    CHAR 150 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 154 : CHAR 145 : CHAR 145 : CHAR 151
    AT @columnaRejilla, @filaRejilla + 5
    CHAR 144 : SET valorCasillaRejilla TO @rejillaPiernaIzq : GOSUB imprimeValorCasillaRejilla
    CHAR 144 : CHAR 32 : CHAR 32 : CHAR 144
    SET valorCasillaRejilla TO @rejillaPiernaDer : GOSUB imprimeValorCasillaRejilla : CHAR 144
    AT @columnaRejilla, @filaRejilla + 6
    CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147 : CHAR 32 : CHAR 32 : CHAR 146 : CHAR 145 : CHAR 145 : CHAR 147
    RETURN
    /**********************************/

    /* Subrutina imprimeValorCasillaRejilla */
    #imprimeValorCasillaRejilla
    IF @valorCasillaRejilla < 100 THEN GOTO imprimeValorCasillaRejillaDecenas
    PRINT 99 : RETURN
    #imprimeValorCasillaRejillaDecenas
    IF @valorCasillaRejilla < 10 THEN GOTO imprimeValorCasillaRejillaUnidades
    PRINT @valorCasillaRejilla : RETURN
    #imprimeValorCasillaRejillaUnidades
    CHAR 32 : PRINT @valorCasillaRejilla : RETURN
    /**********************************/
]]
```

Vamos a guardar nuestro logro en `CronicasDeArkoland.cyd` detrás de lo que ya hay y creamos, como siempre, el fichero `CronicasDeArkoland_dia4.cyd` del día siguiente:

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
]][[CENTER : WAITKEY]]
```

Y tras esto, un merecido descanso... :sleeping:
