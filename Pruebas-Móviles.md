# Monkey testing
Para el caso de las pruebas Monkey, se contaba con varios archivos *.bat (Incluido en la [carpeta](https://github.com/davidtafur24/Parcial1/tree/master/Moviles) del repositorio). Esto permitía ver comportamientos diferentes en las aplicaciones que posiblemente era el resultado de un cambio insertado.

* openEmulator.bat: Permite abrir un emulador para correr la aplicación **limpia**. Como se puede observar en código y en las siguientes imágenes, se realizaba un cold boot y wipe data antes de cada test. Lo anterior con el fin de siempre empezar en el mismo estado del emulador.
* openEmulatorTwo.bat: Permite abrir un emulador para correr la aplicación **modificada**. Como se puede observar en código y en las siguientes imágenes, se realizaba un cold boot y wipe data antes de cada test. Lo anterior con el fin de siempre empezar en el mismo estado del emulador.

    * [COLD BOOT - WIPE DATA](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/ColdBoot.png)
![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/ColdBoot.png)
* installApps.bat: Permite instalar los apk's en ambos emuladores (limpia y modificada)

    * [INSTALACIÓN](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/Install.png)
![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/Install.png)
* monkeyRedHeader.bat: Realiza el Monkey sobre la aplicación **limpia**
* monkeyRedHeaderModificado.bat:  Realiza el Monkey sobre la aplicación **modificada**

# Visual Regression testing

Para la comparación de imágenes, se tomaban capturas de pantalla y se usaba el [demo](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/resembleDemo.png) de resemble.js de manera manual.

![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/resembleDemo.png)

Por ejemplo, para confirmar tres de los cambios, a continuación se muestra el resultado de tres comparaciones:

![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/vrt.png)

![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/vrt2.png)

![](https://github.com/davidtafur24/Parcial1/blob/master/Im%C3%A1genes/vrt3.png)

