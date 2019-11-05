# INICIANDO GIT
=============

## **CONECTANDO GIT CON GITHUB (SERVIDOR)**
>Crear un repositorio en GitHub y darle nombre.
>
>Copiar URL de tu repositorio.
>
>Crear carpeta en tu escritorio (repositorio local), igual que antes con _GitBashHere_.
>
>Mismos comandos que antes:
>
>>&git init
>>
>>&git remote add origin https://github.etc...    //*le decimos la dirección del repositorio de origen*
>>
>>&echo "#NombreDelRepositorio">>README.md    //*GitHub te recomienda este paso. Es crear un archivo readme*
>>
>>&git add README.md
>>
>>&git commit - "firstCommit"
>>
>>&git push -u origin master 
>>  

## CLONANDO UN REPOSITORIO EXISTENTE
Puedes clonar un repositorio con git clone [url]. Por ejemplo, si quieres clonar la librería de Git llamada libgit2 puedes hacer algo así:

**|$ git clone https://github.com/libgit2/libgit2|**
Esto crea un directorio llamado libgit2, inicializa un directorio .git en su interior, descarga toda la información de ese repositorio y saca una copia de trabajo de la última versión. Si te metes en el directorio libgit2, verás que están los archivos del proyecto listos para ser utilizados. Si quieres clonar el repositorio a un directorio con otro nombre que no sea libgit2, puedes especificarlo con la siguiente opción de línea de comandos:

**|$ git clone https://github.com/libgit2/libgit2 mylibgit|**
Ese comando hace lo mismo que el anterior, pero el directorio de destino se llamará mylibgit.

Git te permite usar distintos protocolos de transferencia. El ejemplo anterior usa el protocolo https://, pero también puedes utilizar git:// o usuario@servidor:ruta/del/repositorio.git que utiliza el protocolo de transferencia SSH. 