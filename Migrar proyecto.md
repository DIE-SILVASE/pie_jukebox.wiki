# Guía para migrar el proyecto de SDGII a GitHub Classroom

Esta guia se ha preparado para todos los alumnos de SDGII que quieran realizar la migración al nuevo entorno de control de cambios. Al finalizar, podrán tener todo el código sincronizado en la nube, con control de versiones y con automatizaciones para ver si cumplen los estándares de las distintas versiones.

## 1. Requisitos previos

Antes de esta guía, el alumno deberá tener lo siguiente configurado:

* Tener instalado el entorno de SDGII (MatrixMCU, arm-none-eabi...)
* Tener una cuenta en [Github](https://github.com)

## 2. Configuración en GitHub:

La configuración de GitHub servirá para disponer tanto de control de versiones como de las herramientas de integración continua.

### 2.1 Enlazar GitHub con cuenta UPM

Lo primero de todo es enlazar la cuenta de GitHub con el correo electrónico corporativo (@alumnos.upm.es), lo que se puede realizar desde la sección de ajustes del perfil y la pestaña *Emails* o mediante la siguiente página:

> [https://github.com/settings/emails](https://github.com/settings/emails)

Si el usuario no tiene la sesión iniciada en GitHub, se le solicitará ahora. En esta página se pueden configurar todas las direcciones de correo vinculadas con la cuenta de GitHub. En *add email address*, se deberá insertar la dirección de correo electrónico *@alumnos.upm.es* y hacer click en *Add*.

![Imagen con el cuadro de texto llamadp "Add email address"](img/add_mail.png)

Ahora hay que configurar el correo corporativo como público, para lo que se desplazará hasta la pestaña *Public profile* o el siguiente enlace:

> https://github.com/settings/profile

En el recuadro *public email* seleccionamos nuestra cuenta *@alumnos.upm.es*, haciendo que esta sea visible en el perfil del alumno.

### 2.2 Configuración de claves SSH e identidad de Git:

Ahora el alumno  deberá configurar las claves SSH, lo que le permitirá realizar cambios en repositorios privados de una forma sencilla.

#### 2.2.1 Usuarios de Windows:

Los usuarios de Windows, deberan abrir Git Bash (Debería haberse instalado junto a Git). Al ejecutarlo, se abrirá un terminal parecido al siguiente:

![Terminal de Git Bash](img/git_bash.png)

Una vez realizado esto, podemos pasar al punto [2.2.3](#223-configuración-de-identidad-en-git) y realizar el resto de pasos en este terminal.

#### 2.2.2 Usuarios de Linux:

Los usuarios de linux deben realizar los siguientes pasos en una terminal de linux.

#### 2.2.3 Configuración de identidad en git

Para configurar la identidad, los alumnos deberán escribir los siguientes comandos, Cambiando *&lt;Nombre y apellidos&gt;* y *&lt;Correo electrónico&gt;* por los datos del alumno (Recordando que la cuenta de correo deberá ser la de la UPM *@alumnos.upm.es*).

```
git config --global user.name "<Nombre y apellidos>"
git config --global user.email "<Correo electrónico>"
```

#### 2.2.4 Generación de claves SSH y configuración en GitHub:

Para generar las claves, se deberá introducir el siguiente comando en el mismo teminal que en los pasos anteriores (Sustituyendo el correo *@alumnos.upm.es* en el lugar correspondiente):

```
ssh-keygen -t rsa -b 4096 -C "<Correo @alumnos.upm.es>"
```

Esto abrirá un script para generar una combinación de clave pública y privada. Se puede pensar que la clave privada es com un generador de llaves y la clave pública es como una cerradura. La clave pública puede verificar las llaves generadas por la clave privada sin saberla a ciencia cierta pero no puede generar nuevas llaves.

Lo primero que se solicita es la ubicación donde guardar el archivo, presionamos enter para seleccionar la ruta por defecto. En el siguiente paso se puede introducir una contraseña que se solicitará cada vez que hagamos cambios en el repositorio remoto (aunque no es necesario), cuando se haya introducido la contraseña se deberá pulsar la tecla *Enter*. Sino se quiere introducir ninguna contraseña, símplemente se deberá presionar *Enter* sin escribir nada antes. Posteriormente se pedirá una confirmación de la contraseña. Una vez hecho esto, ya se ha generado el par de claves.

El par de claves tiene la siguiente estructura **Clave privada:** "*&lt;Ruta del archivo&gt;/&lt;Nombre de la clave&gt;*" y **Clave pública:** "*&lt;Ruta del archivo&gt;/&lt;Nombre de la clave&gt;.pub*". El script debe especificar la ruta de ambas:

![par de claves generado](img/par_claves.png)

Ahora se debe consultar el contenido del archivo de la clave pública, para esto se debe escribir el siguiente comando, copiando la ruta completa del archivo de la clave pública.

```
cat <Ruta completa de la clave pública>
```

Una vez mostrado los contenidos del archivo, se deberá copiar la salida al portapapeles. En la configuración del perfil, el alumno debe desplazarse haceia *SSH and GPG keys* y hacer clic en *New SSH key*. También puede ir directamente al siguiente enlace:

> [https://github.com/settings/ssh/new](https://github.com/settings/ssh/new)

Que abre la siguiente página:

![Página add new SSH key](img/new_ssh_key.png)

* En *Title* hay que dar un nombre a esta clave, por ejemplo *"SSH sdg2"*.
* Se deja *Key type* en *Autentication Key*.
* Se pega en *Key* la clave que se había copiado antes.

## 3. Configuración de GitHub classroom:

Una vez que haya acabado con los pasos anteriores, su profesor deberá enviarle un correo con el enlace de invitación a GitHub Classroom (Llegará a la cuenta de correo que haya establecido como principal en los ajustes de GitHub).

## 4. Configuración de los archivos y migración de MatrixMCU:

**Es muy importante que los siguientes pasos se desarrollen en una carpeta distinta a la que alberga la carpeta MatrixMCU usada en SDGII, además se recomienda hacer una copia de seguridad antes de seguir**.

Una vez que haya recibido el correo de la tarea y pueda acceder a la página de GitHub del repositorio, va a comenzar la migración al nuevo entorno de desarrollo. El primer paso es clonar el nuevo repositorio de MatrixMCU. Abra un terminal (Power Shell en windows) diríjase a la carpeta donde quiere almacenarlo (Se creará una carpeta llamada MatrixMCU dentro con todos los archivos) y escriba el siguente comando:

```
git clone --recursive --branch dev-multiplatform git@github.com:DIE-SILVASE/MatrixMCU.git
```

Posteriormente deberá dirigirse mediante el terminal a la carpeta Projects dentro de MatrixMCU, puede utilizar el siguiente comando:

```
cd MatrixMCU/projects
```

Aquí deberá clonar el proyecto de **su** tarea, que es único para cada grupo, por lo que los cambios que realize usted o su compañero solo podrán ser revisados por ustedes o el profesor. En la página web de su repositorio, deberá pulsar el botón *code*, pestaña *ssh* y copiar la url.

![Recuadro ssh clone](img/ssh_clone.png)

En el terminal, deberá escribir el siguiente comando:

```
git clone <url ssh del projecto>
```

Esto sincronizará el repositorio de git en remoto con sus archivos locales, puede abrir vscode para ver la estructura del proyecto, que tiene la siguiente forma:

![Estructura del proyecto](img/jukebox_project.png)

Ahora, el alumno deberá reemplazar las carpetas *port* y *common* por las que está utilizando en su proyecto, simplemente deberá copiar las carpetas originales y pegarlas en el nuevo proyecto, reemplazando los archivos originales. **Se recomienda haber realizado previamente una copia de seguridad**.

Además, el alumno deberá borrar el archivo situado en *port/stm32f4/syscalls.c*, cambiar los archivos situados en *port/stm32f4/src&port_system.c* y *port/stm32f4/include/port_system.h* por los que se porporcionan en la carpeta *migration*.

## 5. Configurar emulación mediante QEMU (Opcional):

Con todos los pasos anteriores, el alumno ya dispone de control de versiones y la capacidad para ejecutar las pruebas en línea mediante el uso de *GitHub Actions*. Estas atomatizaciones utilizan una versión modificada del software de emulación *QEMU*. El alumno puede instalar este software de forma sencilla en su ordenador y emular algunas funciones de la placa como la GPIO, la UART o el I2C, permitiendo ejecutar las pruebas de *port* y *fsm* pero **no** las pruebas de las diferentes versiones.

Para poder ejecutar QEMU, el alumno debe disponer de un ordenador con arquitectura de 64 bits y Windows o Linux.

### 5.1 Descarga de binarios en Windows

TO-DO

### 5.2 Descarga de binarios en Linux

En un terminal desplácese hacia el directorio MatrixMCU que acaba de crear y ejecute el siguiente comando:

```
curl -L -H "Accept: application/vnd.github+json" -H "X-GitHub-Api-Version: 2022-11-28" https://api.github.com/repos/greenlsi/qemu_new/releases/latest | jq -r '.assets[0].browser_download_url' | xargs wget -q
```

El comando descargará la última versión disponible de QEMU en su directorio de MatrixMCU. Ahora deberá ejecutar el siguiente comando y copiar la salida. La necesitará más adelante:

```
echo $(pwd)/qemu_new
```

Abra en vscode el proyecto *jukebox*, además deberá editar el archivo ubicado en *.vscode/launch.json*. Busque en el archivo mediante la combinación de teclado *Ctrl+F* y escriba *"serverpath"*. Deberá añadir la ruta que acaba de copiar anteriormente en la parte de la derecha. Quedará de la siguiente forma:

!["serverpath": "/home/ecmgs/beca/qemu_new/build/qemu-system-arm"](img/serverpath.png)

Deberá realizar esta acción dos veces. Una vez hecho eso puede abrir la pestaña de launch (*F5*) y pulsar sobre la acción *Clean and Debug (emulation)*. Comprobará que el el programa se ejecuta sin necesidad de tener la placa conectada.