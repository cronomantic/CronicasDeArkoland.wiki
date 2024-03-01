# Introducción

## Descripción General

El objetivo de este juego es servir de demostración y tutorial avanzado del la herramienta [ChooseYourDestiny](https://github.com/cronomantic/ChooseYourDestiny), con lo que es recomendable haberse leído antes el [tutorial](https://github.com/cronomantic/ChooseYourDestiny/wiki/TUTORIAL_es) de la misma para poder entender bastantes de los conceptos explicados. También se recomienda tener a mano en todo momento el [manual](https://github.com/cronomantic/ChooseYourDestiny/wiki/MANUAL_es) para poder cosultar la referencia de los comandos y herramientas que se expongan.

En la [wiki](https://github.com/cronomantic/CronicasDeArkaland/wiki) del proyecto se describirán los pasos realizados en forma de capítulos de "jornadas de trabajo", para así ir describiendo el proceso de creación de la aventura de forma paulatina. En el repositorio se irán incluyendo de forma progresiva ficheros con extensión `.CYD` con el código fuente desarrollado para cada jornada de trabajo. El fichero definitivo siempre se llamará `Cronicas De Arkaland.CYD`, y el resto de ficheros generados en cada jornada de trabajo tendrán algún tipo de sufijo en el nombre y estarán enlazados convenientemente en su página correspondiente.

## Preparativos

Si quieres seguir el desarrollo tú mismo, puedes descargarte el repositorio. Dentro de la carpeta `.\ChooseYourDestiny` tienes el código original de la herramienta, con lo que tienes que copiar el fichero `.\ChooseYourDestiny\MakeAdv.bat`, y las carpetas `.\ChooseYourDestiny\dist` y `.\ChooseYourDestiny\tools` al directorio superior de tal maneras que lo tengas en `.\MakeAdv.bat`, y las carpetas `.\dist` y `.\tools`. En cada jornada se te indicará los cambios a realizar en el fichero `.\MakeAdv.bat` para poder ejecutar y probar tú mismo los avances realizados.

También necesitarás algún tipo de emulador para realizar las pruebas. El guión `MakeAdv.bat` ejecuta automáticamente el emulador [Zesarux](https://github.com/chernandezba/zesarux) si éste se encuentra dentro de la carpeta `.\tools\zesarux`, con lo que puedes descargarte el mismo e instalarlo allí. Si prefieres otro emulador, puedes ejecutar el TAP o DSK resultante con él.

Otra herramienta bastante útil que puedes necesitar es un resaltador de sintaxis. Puedes usar el [resaltador](https://github.com/cronomantic/chooseyourdestiny-highlighter.git) para VSCode. De momento no está en el repositorio de extensiones de Microsoft, con lo que tendrás que instalarlo manualmente. En la sección *Releases* del repositorio hay un archivo `VSIX` que puedes instalar en tu VSCode.

Y con esto es suficiente de momento. Cualquier nueva necesidad que surja se describirá en el capítulo correspondiente.

## Agradecimientos

Aprovecho para agradecer a *Javier San José* por darme permiso para usar su librojuego como muestra, a la gente de [CAAD](https://caad.club/) por poner a disposición del todos su "hemeroteca" y sobre todo a *Tranqui69* por su encomiable labor transcribiendo a la Wiki el texto original.

