INICIANDO GIT
============================
Comandos utilizados en el primer trimestre
_______________________________________

**CREAR UN REPOSITORIO LOCAL**
______________________________

Para crear un repositorio local, entramos en la carpeta en la que queramos gestionar versiones (repositorio), o creamos 
una nueva. Hacemos click derecho y seleccionamos _Git Bash Here_ para que nos abra la terminal de comandos:

![Crearcarpeta](https://github.com/nereavega/primerEjercicio/blob/master/imagenes/Captura01.PNG)


LA TERMINAL
__________
Lo primero es siempre escribir *$git init*. Veremos que en la carpeta se ha generado una carpeta _.git_, y el terminal nos situará en la _rama master_. Más adelante, podremos crear nuevas ramas o branches ($git branch):

![GitInit00](https://github.com/nereavega/primerEjercicio/blob/master/imagenes/gitInit.PNG)
![gitInit](https://github.com/nereavega/primerEjercicio/blob/master/imagenes/gitInit2.PNG)


Después nos vamos a identificar con un nombre de usuario y contraseña. Esto es una buena costumbre sobre todo cuando vamos a trabajar en un repositorio servidor. Para ello escribimos en dos comandos:

$git config --global --add user.name "nombreUsuario"

$git config --global --add user.email "nuevo@correo.com 


Podemos echar un vistazo a la configuración así:

$git config --global --list

![gitConfig](https://github.com/nereavega/primerEjercicio/blob/master/imagenes/gitConfig.PNG)


Al hacer esto, nos mostrará si hay otros perfiles asociados a ese git. Si hubiese cosas que no nos interesa que haya y queremos borrarlo todo, podemos escribir: 

$git config --global --unset-all user.name

$git config --global --unset-all user.email


Después introduciríamos el nombre de usuario y contraseña.