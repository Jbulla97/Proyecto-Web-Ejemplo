## Descripcion
- Este proyecto tiene como fin ser ejemplo de ejecucion y manejo de comandon de Git.
- El archivo html y css son simples y son solo de demostracion, su contenido y estilos son simples.

## Creacion del proyecto
- Inicialmente se crea un repositorio en Git Hub
- Se clona dicho repositorio al trabajo local (pc)
- Se añada o crea archivo html y css

## Modificaciones
- Se realizan cambio y se ejecuta en la consola de Git Bash los siguientes comandos: git add (para gregar el archivo), git commit -am (para comentar y preparar el archivo o archivos) y git push (para subir los archivos o cambios a Git Hub).

## Ramas
- La rama principal (main), los archivos html y css base y la rama feature-mejora-estilo, se enfocara en dar estilos y mejoras la pagina web.
- Se crea una nueva rama con el comando git checkout -b feature-mejora-estilo, en la cual se realizan los cambios esteticos para mas adelante unirlos a la rama main.
- Posicionado en la rama main se ejecuta el comando git merge feature-mejora-estilo para unir los cambios de ambas ramas.
- Se realiza un conflicto realizando cambios a las ramas por medio de una modificacion a la misma linea de codigo en el mismo archivo html; esto conlleva a tener que validar el codigo y tomar una decion de que cambio conservar, finalmente se considera fucionar ambos cambios, ya que no afecta funcionalidad ni estetica.
- Para conservar los cambios considerados se ejecuta el comando git commit -am "Se resuelve conflicto fucionando los cambios"
- Finalmente se ejecuta el comando git push para subir los cambios a Git Hub.
