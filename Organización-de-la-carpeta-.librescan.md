Dentro de la carpeta oculta .librescan usted podrá en contra la siguiente organización:


 1.**Un archivo oculto .config.yaml:** En el cual se encuatra la configuración general de LibreScan. En este archivo se puede encontrar el correo oficial de LibreScan. Después presenta una información pequeña acerca de los proyectos.  Donde last-id contiene el número del último proyecto que se a realizado en LibreScan y además, hay un path con la dirección de donde se encuentran los proyecto existentes.
 Ejemplo:
```
 email-receiver: librescan@gmail.com
project:
  last-id: 15
  path: /home/anabelly/LibreScanProjects
```

2.**Un archivo oculto .defaultProyectConfig.yaml:** Este archivo contiene la plantilla que cada proyecto va a tener con su configuración específica. 

3.**Un archivo oculto .librescan.log:** En este archivo se puede encontrar una bitácora de errores o de acciones más relevantes que pasan en la aplicación.

4.**Un archivo oculto projects.yaml:** Este archivo cuenta con el nombre de cada uno de los proyectos existentes en LibreScan. Y para cada uno de estos proyectos, cuenta con la fecha en que se creo el proyecto, la descripción del documento escaneado y por último el nombre del documento. 
Ejemplo:
```
L13:
  creation_date: 02/21/17 11:30:54
  description: Libro de Dasso saldivar
  name: Garcia Marquez El viaje a la semilla
```
