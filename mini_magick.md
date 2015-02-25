# mini_magick wiki

Esta wiki es para instalar la gema que nos permitirá agregar/cambiar la imagen del perfil de un usuario


1.- Primero debemos movernos a la branch "develop" con **git checkout develop**

2.- Luego hacemos un **git pull** para obtener los cambios que se encuentran en la rama develop del proyecto en github

3.- ejecutamos el comando **bundle install**

4.- Cuando termine ejecutamos el comando importante para que la gema funcione: **sudo apt-get install imagemagick --fix-missing**

5.- el siguiente comando que debemos ejecutar es **rake db:setup**

6.- una vez que terminemos con los primeros 5 pasos abrimos el servidor **(comando rails server)** e ingresamos con un usuario, nos dirigimos a la pagina para editar su perfil e intentamos subir una foto, lo cual nos debe redirigir a otra pagina mostrándonos que el cambio de foto de perfil ha sido exitoso.

7.- cualquier duda o aclaración que pregunten en el chat de facebook o en alguno de nuestros sitios de comunicación oficial de acuerdo al proceso de comunicación XD.