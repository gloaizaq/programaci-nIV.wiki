**Guía rápida de Git**

Esta guía solamente muestra como usar git como programa independiente, no integrado con Visual Studio.

Creo que es mejor aprender de esta forma antes de integrarlo a Visual Studio, para entender el funcionamiento de Git como tal.

Esta guía asume que ya git está instalado en la máquina. En caso de que no sea así, los pasos para la instalación están [AQUÍ](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)


**Crear el directorio o repositorio**

Git mayormente trabaja de forma local, por lo que es necesario que exista un directorio en el cual van a estar todos los archivos, en nuestro caso va a ser la carpeta donde el visual guarda el proyecto.

Para movernos a ese directorio se usa el comando _cd_, por ejemplo _cd /Visual 2015/proyectos/miproyecto_

**Inicializar Git**

Con el comando _git init_ podemos inicializar el directorio como repositorio de git.

**Ver el estado de Git**

_git status_ nos muestra el estado actual de los archivo, si se borró, creó o actualizó algo. Pero si no le decimos que vea esos cambios no va a hacer nada hasta que ejecutemos el siguiente comando.

**Agregar o borrar archivos**

Luego de ejecutar el _git status_ que nos muestra que archivos se han modificado, podemos agregar esos archivos al repositorio como tal con el comando _git add nombreArchivo_ para que git lo tome en cuenta en el siguiente commit (adelante se explica el commit)

**Hacer un commit**

Para aplicar los cambios en los archivos usamos el comando _git commit -m "Mensaje"_. Donde dice mensaje podemos cambiarlo por algo que describa los cambios que hicimos en el código.

**Ramas**

En Git existen ramas, que sirve para separar el código de nuestro código principal, y luego unirlo cuando esté probado.

Para crear una rama se usa _git branch -b nombreDeLaRama_ 

**Agregar repositorio remoto**

Todo lo anterior ha sido local, pero como vamos a trabajar en equipo hay que subir los cambios a un repositorio compartido. Primer tenemos que agregar ese repositorio con el comando: _git remote add origin https://github.com/gloaizaq/programaci-nIV_ 
origin es el alias del repositorio, así podemos usarlo más fácil.
Con el comando _git remote -v_ podemos ver una lista de los repositorios remotos que tenemos.

**"Empujar" los cambios**

Cuando ya hicimos los cambios necesarios en nuestro repositorio local tenemos que "empujarlos" al repositorio remoto, para eso usamos: _git push origin master_. Esto pone en el repositorio origin, en la rama master nuestro commit.

**"Jalar" el código**

Así como empujamos el código también tenemos que jalarlo para tener actualizado todo. Si algún compañero hace un cambios en código, nosotros tenemos que "jalar" esos cambios a nuestro repositorio local, para eso usamos el comando: _git pull origin master_.

**Configurar credenciales**

GitHub pide usuario y contraseña cada vez que nos comunicamos con el servidor remoto, pero hay un comando para guardar las credenciales, tenemos que ejecutar: _git config credential.helper store_ y luego en la siguiente autenticación que hagamos git automaticamente va a guardar las credenciales.

**Resumen de comandos**

_git init_

_git status_

_git add_

_git commit -m "first commit"_

_git checkout (-b) rama_

_git remote add origin https://github.com/gloaizaq/repositorio_

_git remote remove origin_

_git remote -v_

_git config credential.helper store_

_git push origin master_

_git branch_

_git log_

_git pull origin master_