# ¡Bienvenido/a a la wiki de A.V. Android 

## Tabla de contenidos.

* [Introducción.](#introducción)
 * [Introducción a la Aplicacion.](##introducción-a-la-Aplicacion)
* [Contenidos.](#contenidos)
 * [Caracteristicas de la aplicacion.](##Caracteristicas-de-la-aplicacion)
  *[Apis y Librerias usadas](#Apis-y-Librerias-usadas)
  *[Metodos y Funciones](#Metodos-y-funciones)

## Introducción.
### Introducción a la Aplicacion.
Esta aplicacion, es un programa para el control de los clientes y vehiculos de un taller mecanico. Contiene 3 clases principales, y 2 glades, una carpeta html con la documentacion generada por epydoc, otra llamada dist, con el tar.gz generado por el distutils, comentar que he intentado hacer el setuptools y el py2exe tambien para generar el .exe para windows y daba error de que faltaban archivos dll. Y un archivo pdf, que es el que genera el Generarpdf.py

## Contenidos.
### Caracteristicas de la aplicacion.
>  Explicacion del contenido. Consta de 3 clases principales:
* Login: Contiene los metodos necesarios para cargar la interfaz de identificacion para el usuario y que no entre nadie que no sepa la contraseña, el usuario por defecto es "taller" y la pass: "root"
* Taller: Contiene todos los metodos de insercion, borrado, modificacion y consulta a la base de datos, contiene la tabla en la que se muestran todos los datos y castea las inserciones para que no haya errores de escritura.
* Generarpdf: Simplemente contiene los imports de la libreria reportlab y el codigo correspondiente para generar el pdf automaticamente, se le llama directamente en el Taller.py
* Setup.py: Clase generada para crear el ejecutable del programa, bien fuera en tar.gz para linux, el cual consegui hacer mediante Distutils, o exe para windows, pero cabe mencionar que he intentado generarlo con los 3 tipos de funciones que hay(distutils,setuptools, y py2exe) y con todos me decia que faltaban dlls.

> Metodos y funciones(mas interesantes):
* tooltip: He conseguido añadir tooltips a los botones que estan en la toolbar del Taller.glade, cuando pones el raton encima de cualquier boton te da una pequeña descripcion de lo que hace cada boton.
* Popup: Es una ventana emergente con un label, al que le pasamos por parametro, un texto que segun el metodo cambia para ir guiando al usuario.
* delete: Borra una fila de la base de datos, seleccionandola en la tabla
* modificar: modifica una fila de la base de datos a traves de la matricula, ya que es la clave primaria.


Proyecto realizado y distribuido por David Pazó López