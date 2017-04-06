# Ejecutar LibreScan en modo Desarrollador

También conocido como "modo dev", permite ejecutar LibreScan sin cámaras.

Algunos puntos a tomar en cuenta:

 * En lugar de capturar fotos, se procede a seleccionar parejas de fotos ya existentes dentro del folder src/resources/devModePics y estas son copiadas en rutaDelProyecto/raw como lo haría cada cámara. Se van agarrando las fotos en orden y si se terminan se empiezan a repetir (de forma circular).

 * En la ruta src/resources/devModePics pueden encontrar 4 imágenes de ejemplo para que sigan el formato. Es importante  mantener el orden como lo harían las cámaras (tanto la página como la rotación). Pueden poner todas las imágenes que deseen mientras sean pares y sigan el formato.

 * Por el momento Capturar y Recapturar hacen lo mismo (no se reemplazan).


**Ejecución**

`
$ python3 main.py web --dev
`


