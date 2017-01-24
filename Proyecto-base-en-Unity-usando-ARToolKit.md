###Para crear un proyecto sencillo en Unity usando ARToolKit haz lo siguiente: 

> **Paso 1 :** Crear un proyecto en Unity


> **Paso 2 :** Importar la libreria de Unity del paquete descargado previamente de la página de ARToolKit disponible en:  <https://artoolkit.org/download-artoolkit-sdk>. Si no conoce que puede o no puede importar, acepte todo lo que contiene la libreria.

> **Paso 3 :** Crear un `GameObject`, usualmente con el nombre "ARToolKit" y agregarle el script `ARController` que maneja la actualización de la librería. Adicionalmente agregue a este objeto tantos scripts de `ARMarker` como marcas desee reconocer en su aplicación, escribiéndoles un nombre apropiado y nmemónico. **Todos los elementos de la escena deben ser hijos de este objeto**

> **Paso 4:** Crear un `GameObject` que sea la escena principal del mundo virtual, usualmente llamado "Scene root" y agregarle el script `AROrigin` que se encarga de inicializar el mundo virtual de ARToolKit.

> **Paso 5:** Crear un objeto `Camara` y agregarle el script ARCamera

> **Paso 6:** Crear un GameObject que representa el objeto que se desea rastrear y agregarle el script ARTrackedObject que representa la marca, lo que se desea desplegar en el mundo virtual cuando se reconoce esta marca debe aparecer como hijo de este objeto. Importante: la marca a reconocer debe estar asociada a un ARMarker.

Y listo! Puede agregar más marcas y objetos virtuales para crear una aplicación completa. Para más información visite: http://artoolkit.org/documentation/doku.php?id=6_Unity:unity_getting_started 