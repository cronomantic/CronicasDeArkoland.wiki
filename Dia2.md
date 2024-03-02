# Dia 2

## Preparativos del día

Vamos a editar el archivo `MakeAdv.bat` de nuevo, pero cambiando al día 2:

```batch
@echo off  &SETLOCAL

REM ---- Configuration variables 

REM Name of the game
SET GAME=CronicasDeArkoland_dia2
REM This name will be used as:
REM   - The file to compile will be test.cyd with this example
REM   - The name of the TAP file or +3 disk image

```

## Generación del personaje

Antes de las instrucciones, he decidido hacer antes la asignación de las estadísticas del protagonista. He preferido pasar a este punto porque necesito antes de hacer las instrucciones, tener las estadísticas antes. Ya veréis por qué.

La "generación del personaje" del [librojuego](https://wiki.caad.club/index.php/CAAD_1), consiste en hacer una serie de tiradas de dados y sumar valores para establecer las estadísticas que usaremos en el juego; proceso tradicional en cualquier juego de rol. 

Siguiendo las instrucciones, he llegado a esto:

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
    /* Declaración de variables */

    DECLARE 0 AS PuntosVitales
    DECLARE 7 AS Destreza
    DECLARE 8 AS Suerte

    DECLARE 1 AS ProteccionCabeza
    DECLARE 2 AS ProteccionBrazoIzq
    DECLARE 3 AS ProteccionBrazoDer
    DECLARE 4 AS ProteccionPiernaIzq
    DECLARE 5 AS ProteccionPiernaDer
    DECLARE 6 AS ProteccionCuerpo

    DECLARE 9 AS NumRacionesComida
    DECLARE 10 AS NumDoblones

    #GeneracionPersonaje
    RANDOMIZE
    CLEAR

    SET PuntosVitales TO RANDOM(12)
    SET PuntosVitales TO @PuntosVitales + 18 + 1
    SET Destreza TO RANDOM(12)
    SET Destreza TO @Destreza + 1
    SET Suerte TO RANDOM(12)
    SET Suerte TO @Suerte + 3 + 1

    SET ProteccionCabeza TO RANDOM(6)
    SET ProteccionCabeza TO @ProteccionCabeza + 11 + 1
    SET ProteccionBrazoIzq TO RANDOM(6)
    SET ProteccionBrazoIzq TO @ProteccionBrazoIzq + 10 + 1
    SET ProteccionBrazoDer TO RANDOM(6)
    SET ProteccionBrazoDer TO @ProteccionBrazoDer + 10 + 1
    SET ProteccionPiernaIzq TO RANDOM(6)
    SET ProteccionPiernaIzq TO @ProteccionPiernaIzq + 10 + 1
    SET ProteccionPiernaDer TO RANDOM(6)
    SET ProteccionPiernaDer TO @ProteccionPiernaDer + 10 + 1
    SET ProteccionCuerpo TO RANDOM(6)
    SET ProteccionCuerpo TO @ProteccionCuerpo + 12  + 1

    SET NumRacionesComida TO 4
    SET NumDoblones TO RANDOM(12)
    SET NumDoblones TO @NumDoblones + 18  + 1

    TAB 7]]Estadísticas:

- Puntos Vitales: [[PRINT @PuntosVitales]]
- Destreza:       [[PRINT @Destreza]]
- Suerte:         [[PRINT @Suerte]]

- Protección Cabeza:     [[PRINT @ProteccionCabeza]]
- Protección Brazo Izq.: [[PRINT @ProteccionBrazoIzq]]
- Protección Cuerpo:     [[PRINT @ProteccionCuerpo]]
- Protección Brazo Der.: [[PRINT @ProteccionBrazoDer]]
- Protección Brazo Izq.: [[PRINT @ProteccionPiernaIzq]]
- Protección Brazo Der.: [[PRINT @ProteccionPiernaDer]]

- Doblones:           [[PRINT @NumDoblones]]
- Raciones de comida: [[PRINT @NumRacionesComida]]

[[CENTER : WAITKEY : GOTO GeneracionPersonaje]]

```

Como puedes ver, he declarado una serie de variables que usaremos de ahora en adelante. Para simular las tiradas de dados, usamos el comando `SET x TO RANDOM(n)`, que nos da un número aleatorio entre 0 y n-1 y lo guardamos en la variable x. Con lo que para simular la tirada de un dado, hacemos `SET x TO RANDOM(6)`, pero un dado no es de 0 a 5, sino de 1 al 6, con lo que tendremos que sumar 1 después. Lo hacemos junto con los modificadores posteriores siguiendo las instrucciones del librojuego.

El resultado, tras varias pulsaciones, resulta razonablemente "aleatorio":

![Image1](images/dia002_01.png)

![Image2](images/dia002_02.png)

![Image3](images/dia002_03.png)


Gracias a una sugerencia de Pablo Martinez en el canal de Telegram de Retroaventuras, ahora podemos hacer `SET x TO RANDOM(min, max)`, que nos da un número aleatorio entre min y max, ambos incluidos, con lo que ahora la tirada de un dado la podemos simular con `SET x TO RANDOM(1, 6)`, lo que nos evita tener que sumar 1 posteriormente, quedándonos así:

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
    /* Declaración de variables */
    DECLARE 255 AS tmp1
    DECLARE 254 AS tmp2
    DECLARE 253 AS tmp3
    DECLARE 252 AS tmp4

    DECLARE 0 AS PuntosVitales
    DECLARE 7 AS Destreza
    DECLARE 8 AS Suerte

    DECLARE 1 AS ProteccionCabeza
    DECLARE 2 AS ProteccionBrazoIzq
    DECLARE 3 AS ProteccionBrazoDer
    DECLARE 4 AS ProteccionPiernaIzq
    DECLARE 5 AS ProteccionPiernaDer
    DECLARE 6 AS ProteccionCuerpo

    DECLARE 9 AS NumRacionesComida
    DECLARE 10 AS NumDoblones

    #GeneracionPersonaje
    RANDOMIZE
    CLEAR

    SET PuntosVitales TO RANDOM(1,12)
    SET PuntosVitales TO @PuntosVitales + 18
    SET Destreza TO RANDOM(1,12)
    SET Suerte TO RANDOM(1,12)
    SET Suerte TO @Suerte + 3

    SET ProteccionCabeza TO RANDOM(1,6)
    SET ProteccionCabeza TO @ProteccionCabeza + 11
    SET ProteccionBrazoIzq TO RANDOM(1,6)
    SET ProteccionBrazoIzq TO @ProteccionBrazoIzq + 10
    SET ProteccionBrazoDer TO RANDOM(1,6)
    SET ProteccionBrazoDer TO @ProteccionBrazoDer + 10
    SET ProteccionPiernaIzq TO RANDOM(1,6)
    SET ProteccionPiernaIzq TO @ProteccionPiernaIzq + 10
    SET ProteccionPiernaDer TO RANDOM(1,6)
    SET ProteccionPiernaDer TO @ProteccionPiernaDer + 10
    SET ProteccionCuerpo TO RANDOM(1,6)
    SET ProteccionCuerpo TO @ProteccionCuerpo + 12

    SET NumRacionesComida TO 4
    SET NumDoblones TO RANDOM(1,12)
    SET NumDoblones TO @NumDoblones + 18

    TAB 7]]Estadísticas:

- Puntos Vitales: [[PRINT @PuntosVitales]]
- Destreza:       [[PRINT @Destreza]]
- Suerte:         [[PRINT @Suerte]]

- Protección Cabeza:     [[PRINT @ProteccionCabeza]]
- Protección Brazo Izq.: [[PRINT @ProteccionBrazoIzq]]
- Protección Cuerpo:     [[PRINT @ProteccionCuerpo]]
- Protección Brazo Der.: [[PRINT @ProteccionBrazoDer]]
- Protección Brazo Izq.: [[PRINT @ProteccionPiernaIzq]]
- Protección Brazo Der.: [[PRINT @ProteccionPiernaDer]]

- Doblones:           [[PRINT @NumDoblones]]
- Raciones de comida: [[PRINT @NumRacionesComida]]

[[CENTER : WAITKEY : GOTO GeneracionPersonaje]]
```

Pero podemos mejorarlo más. El compilador es capaz de resolver las operaciones que sean constantes, es decir, no dependientes de variables, evitándole el trabajo al motor en el Spectrum, ahorrando tiempo y memoria. Con esto, vamos a hacer las sumas dentro de los `RANDOM`:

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
    /* Declaración de variables */
    DECLARE 255 AS tmp1
    DECLARE 254 AS tmp2
    DECLARE 253 AS tmp3
    DECLARE 252 AS tmp4

    DECLARE 0 AS PuntosVitales
    DECLARE 7 AS Destreza
    DECLARE 8 AS Suerte

    DECLARE 1 AS ProteccionCabeza
    DECLARE 2 AS ProteccionBrazoIzq
    DECLARE 3 AS ProteccionBrazoDer
    DECLARE 4 AS ProteccionPiernaIzq
    DECLARE 5 AS ProteccionPiernaDer
    DECLARE 6 AS ProteccionCuerpo

    DECLARE 9 AS NumRacionesComida
    DECLARE 10 AS NumDoblones

    #GeneracionPersonaje
    RANDOMIZE
    CLEAR

    SET PuntosVitales TO RANDOM(1 + 18, 12 + 18)
    SET Destreza TO RANDOM(1,12)
    SET Suerte TO RANDOM(1 + 3, 12 + 3)

    SET ProteccionCabeza TO RANDOM(1 + 11, 6 + 11)
    SET ProteccionBrazoIzq TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionBrazoDer TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionPiernaIzq TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionPiernaDer TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionCuerpo TO RANDOM(1 + 12, 6 + 12)

    SET NumRacionesComida TO 4
    SET NumDoblones TO RANDOM(1 + 18, 12 + 18)

    TAB 7]]Estadísticas:

- Puntos Vitales: [[PRINT @PuntosVitales]]
- Destreza:       [[PRINT @Destreza]]
- Suerte:         [[PRINT @Suerte]]

- Protección Cabeza:     [[PRINT @ProteccionCabeza]]
- Protección Brazo Izq.: [[PRINT @ProteccionBrazoIzq]]
- Protección Cuerpo:     [[PRINT @ProteccionCuerpo]]
- Protección Brazo Der.: [[PRINT @ProteccionBrazoDer]]
- Protección Brazo Izq.: [[PRINT @ProteccionPiernaIzq]]
- Protección Brazo Der.: [[PRINT @ProteccionPiernaDer]]

- Doblones:           [[PRINT @NumDoblones]]
- Raciones de comida: [[PRINT @NumRacionesComida]]

[[CENTER : WAITKEY : GOTO GeneracionPersonaje]]

```

Con esto ya tenemos hecha la generación de personaje. Ha sido fácil, ¿verdad?

## Números "Pseudoaleatorios"

Un detalle importante es el `RANDOMIZE`. Si consultas el [manual](https://github.com/cronomantic/ChooseYourDestiny/wiki/MANUAL_es), verás que dice que inicializa la semilla del generador de números aleatorio usando el número de fotogramas transcurridos desde que se encendió la máquina. Este tema es bastante *importante* para entender el motivo; va a ser una disertación un poco rollo pero creo que merece la pena para explicación para entender el problema.

Un problema clásico de los ordenadores siempre ha sido la generación de números aleatorios. Esto es debido a que un ordenador, por su naturaleza, es de todo menos aleatorio, y de hecho *si fuese aleatorio nos sería inútil*. Siempre queremos que 2+2 sea igual a 4 ¿verdad?

Sin embargo, en ciertas ocasiones necesitamos algo al azar en los programas, como en el caso de la tirada de un dado. La técnica empleada para **simular** azar ha sido la de los números "pseudoaleatorios". Sin entrar en mucho detalle, consiste en una compleja función matemática o lógica que si se aplica sucesivamente a un número, nos da una secuencia **aparentemente** aleatoria. Esta técnica sigue siendo empleada hoy en día. ¿te suena la expresión "generación procedural"? Pues está basada en esto.

Nótese las palabras destacadas del párrafo anterior, porque esa secuencia de números "aleatorios" es una ilusión, no es realmente aleatoria. Si aplicamos esa función sobre el mismo valor inicial, nos dará siempre la misma secuencia, con lo que el truco del mago queda al descubierto. Para tener verdadera aleatoriedad necesitamos que ese valor inicial, llamado **semilla**, proceda de una fuente **realmente** aleatoria, como un suceso no predecible.

Hoy en día, los ordenadores y CPUs tienen fuentes de aleatoriedad incorporadas basadas en diversos sistemas, debido a su utilidad en criptografía. Hace 20 años, los PCs usaban el reloj del sistema como fuente de la semilla, ya que nunca ejecutarás el programa a la misma hora, el mismo día y en el mismo segundo, a menos que te molestes en cambiar la hora para ello... Cosa que, por supuesto, nadie hacía.

¿Y qué pasa con los humildes ordenadores de 8 bits, que no tienen reloj interno? Pues usan algo similar. En el caso del Spectrum, la ROM usa el contador de fotogramas, la variable llamada `FRAMES`. Cada vez que el Spectrum genera un fotograma de imagen para el televisor, la ROM incrementa este número, con lo que tenemos el número de fotogramas transcurridos desde que se encendió la máquina.

Los que hayan dado sus pinitos en BASIC, recordarán que en los libros del tema indicaban que se tenía que usar la instrucción `RANDOMIZE` al principio del programa, si queríamos usar `RND` para generar un número aleatorio. Lo que hacía `RANDOMIZE` era cargar la semilla del generador pseudoaleatorio del BASIC con el contenido de la variable `FRAMES`. En su día, esto era completamente razonable ya que el tiempo que transcurría desde que encendías la máquina, tecleabas o cargabas el programa de la cinta y le dabas al `RUN` era algo bastante aleatorio.

El problema es que, con los emuladores, esto ya no sirve. Los emuladores cargan directamente las cintas o los discos, sin necesidad (algunos) de hacer `LOAD""` y de forma acelerada, con lo que el tiempo que se recoge de la variable `FRAMES`, **es siempre el mismo**... Nos hemos cargado la aleatoriedad... :cursing_face:
El `RANDOMIZE` del **CYD** está basado en el mismo sistema que el del BASIC, así que está sujeto al mismo problema. ¿Qué podemos hacer?

La solución es no depender del tiempo de carga, y basarlo en las interacciones del usuario. Como antes de llegar a esta sección, el jugador va a tener que leer texto y pulsar teclas para avanzar, ese tiempo podemos considerarlo como "suficientemente aleatorio". Por tanto, justo antes de entrar a esta sección, es cuando tenemos que hacer el `RANDOMIZE`.

Una nota importante, y que puede que hayas notado, es que el programa anterior hace `GOTO` *antes* del `RANDOMIZE`. Esto **no sería correcto**, los números generados son "suficientemente aleatorios", pero para que el generador realmente funcione bien sólo lo tenemos que hacer ésto una vez, justo antes de entrar en esta sección, como ya se ha dicho. Aquí lo estamos haciendo así de momento porque no tenemos realmente nada delante de esta sección, pero en el "producto final", si permitimos volver a hacer tiradas de dados si no estamos satisfechos, lo tendremos que hacer como acabo de indicar, saltándonos el `RANDOMIZE`.

Sin embargo, si permitimos que al final de la aventura o si nos matan volvamos a empezar, no es problema volver a ejecutar el `RANDOMIZE`, ya que habrá pasado un número de fotogramas lo suficientemente grande como para seguir siendo aleatorio. El secreto es que la nueva semilla sea lo suficientemente diferente del valor anterior para generar una secuencia diferente.

Y esto trae a colación un nuevo dilema... ¿Permitimos al jugador que vuelva a tirar los dados?

## Haciendo trampas al solitario.

Vamos a ser sinceros. Los que hayan jugado a librojuegos siempre hemos vuelto a tirar los dados cuando ha salido un resultado con el que no estamos conformes. No es lo correcto según las reglas, pero lo hemos hecho.

Tampoco es algo tan raro. Muchos de los juegos de rol convertidos a ordenador tienen en cuenta esta posibilidad en sus creaciones de personajes, y permiten hacer "reroll", es decir, volver a hacer todas tiradas de dados. Lo que no permiten es volver a hacer tiradas individuales hasta que salga el mejor valor para cada estadística. O todo o nada. Algunos, como mucho, dejan sacar una serie de valores y asignarlos como queramos, pero sólo esos valores... Hay muchas posibilidades.

Javier no detalla esto en su librojuego, dejándolo al criterio y "moral" del jugador. En este caso, voy a tomar la decisión de permitir hacer "reroll", más que nada porque está ya casi hecho para probar la aleatoriedad. Eso sí, se hacen todas las tiradas de nuevo. O todo o nada. Si quisiese ser más estricto, sólo permitiría un cierto número de tiradas, pero lo dejaré así.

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
    /* Declaración de variables */
    DECLARE 255 AS tmp1
    DECLARE 254 AS tmp2
    DECLARE 253 AS tmp3
    DECLARE 252 AS tmp4

    DECLARE 0 AS PuntosVitales
    DECLARE 7 AS Destreza
    DECLARE 8 AS Suerte

    DECLARE 1 AS ProteccionCabeza
    DECLARE 2 AS ProteccionBrazoIzq
    DECLARE 3 AS ProteccionBrazoDer
    DECLARE 4 AS ProteccionPiernaIzq
    DECLARE 5 AS ProteccionPiernaDer
    DECLARE 6 AS ProteccionCuerpo

    DECLARE 9 AS NumRacionesComida
    DECLARE 10 AS NumDoblones

    #GeneracionPersonaje
    RANDOMIZE
    #Reroll
    CLEAR

    SET PuntosVitales TO RANDOM(1 + 18, 12 + 18)
    SET Destreza TO RANDOM(1,12)
    SET Suerte TO RANDOM(1 + 3, 12 + 3)

    SET ProteccionCabeza TO RANDOM(1 + 11, 6 + 11)
    SET ProteccionBrazoIzq TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionBrazoDer TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionPiernaIzq TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionPiernaDer TO RANDOM(1 + 10, 6 + 10)
    SET ProteccionCuerpo TO RANDOM(1 + 12, 6 + 12)

    SET NumRacionesComida TO 4
    SET NumDoblones TO RANDOM(1 + 18, 12 + 18)

    TAB 7]]Estadísticas:

- Puntos Vitales: [[PRINT @PuntosVitales]]
- Destreza:       [[PRINT @Destreza]]
- Suerte:         [[PRINT @Suerte]]

- Protección Cabeza:     [[PRINT @ProteccionCabeza]]
- Protección Brazo Izq.: [[PRINT @ProteccionBrazoIzq]]
- Protección Cuerpo:     [[PRINT @ProteccionCuerpo]]
- Protección Brazo Der.: [[PRINT @ProteccionBrazoDer]]
- Protección Brazo Izq.: [[PRINT @ProteccionPiernaIzq]]
- Protección Brazo Der.: [[PRINT @ProteccionPiernaDer]]

- Doblones:           [[PRINT @NumDoblones]]
- Raciones de comida: [[PRINT @NumRacionesComida]]

¿Estás satisfecho con estos valores?

[[TAB 4: OPTION GOTO GeneracionPersonaje : INK 4]]Sí.[[INK 7]]

[[TAB 4: OPTION GOTO Reroll : INK 2]]No.[[INK 7]]
[[CHOOSE]][[CENTER : WAITKEY : GOTO GeneracionPersonaje]]
```

Dándole a "No", veremos que la aleatoriedad es bastante convincente:

![Image4](images/dia002_04.png)

![Image5](images/dia002_05.png)

![Image6](images/dia002_06.png)

De momento, si le damos a sí volvemos a la generación del personaje *antes* del `RANDOMIZE`, para comparar resultados. Pero en el futuro irá al comienzo real de la aventura.

De momento, vamos a dejarlo aquí y vamos a copiar el contenido de `CronicasDeArkoland_dia2.cyd` justo después de lo que ya teníamos en `CronicasDeArkoland.cyd`, porque ya tenemos estas partes "completadas", aunque lo tendremos que editar después para ajustarlo todo.

Vamos a crearnos el fichero `CronicasDeArkoland_dia3.cyd` para el próximo día, con nuestra plantilla habitual:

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

Y ya seguiremos otro día.
