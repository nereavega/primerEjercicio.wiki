| COMANDO  | DESCRIPCIÓN |
| ------------- | ------------- |
| **`& git init`**  | Crear archivo _.git_  |
| **`$ git config --global --add user.name "nombreUsuario"`** | Identificarse con nombre de usuario  |
| **`$ git config --global --add user.email "nuevo@correo.com`** | Identificarse con correo electrónico  |
| **`$ git config --global --list`** | Ver la lista de usuarios y correos vinculados |
| **`$ git config --global --unset-all user.name`**  | Borrar todos los nombre de usuario vinculados  |
| **`$ git config --global --unset-all user.email`**  | Borrar todos los emails de usuario  |
| **`& git remote add origin https://github.etc...`**  | Le decimos la dirección del repositorio de origen  |
| **`& echo "#NombreDelRepositorio">>README.md`**  | Crear un archivo en un repositorio  |
| **`& git add README.md`**  | Añadir el fichero para hacer commit  |
| **`& git commit -m "firstCommit"`**  | Hacer _commit_(confirmaciones de cambios) y guardar con un comentario (-m) |
| **`& git pull origin master`**  | Baja la versión del repositorio de origen en el momento  |
| **`$ git push origin master`**  | Crear archivo _.git_  |
| **`& git init`**  | Crear archivo _.git_  |
| **`& git status --oneline`**  | Resumen del estado  |

# **Procedimientos básicos para ramificar y fusionar**
Vamos a presentar un ejemplo simple de ramificar y de fusionar, con un flujo de trabajo que se podría presentar en la realidad. Imagina que sigues los siquientes pasos:

Trabajas en un sitio web.
Creas una rama para un nuevo tema sobre el que quieres trabajar.
Realizas algo de trabajo en esa rama.
En este momento, recibes una llamada avisándote de un problema crítico que has de resolver. Y sigues los siguientes pasos:

Vuelves a la rama de producción original.
Creas una nueva rama para el problema crítico y lo resuelves trabajando en ella.
Tras las pertinentes pruebas, **fusionas (merge)** esa rama y la **envías (push)** a la rama de producción.
Vuelves a la rama del tema en que andabas antes de la llamada y continuas tu trabajo.

| COMANDO  | DESCRIPCIÓN |
| ------------- | ------------- |
| **`& git branch nombre`**  | Crear rama  |
| **`& git checkout nombre`**  | Meterse dentro de esa rama para trabajar desde ella o también activar esa rama  |
| **`& git merge`**  | Hacer merge. "Fusionar" los cambios en la rama master, habrá que hacer commit para confirmar.  |
| **`& git branch -d nombreRama`**  | Borrar una rama  |


| ENLACES DE INTERES |
| -------------
| [https://dev.to/juni/git-and-github---must-know-commands-to-make-your-first-commit-333c](https://dev.to/juni/git-and-github---must-know-commands-to-make-your-first-commit-333c) |