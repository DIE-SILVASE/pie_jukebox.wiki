# Caso de uso usando control de versiones & tests automatizados

Esta guía intenta generar un caso de uso en el que se utiliza GitHub para realizar el control de versiones y GitHub Actions para la ejecución de tests automatizados.

## 1. Requisitos previos

Antes de esta guía, el alumno ha de tener:

* Tener instalado el entorno de SDGII (MatrixMCU, arm-none-eabi...)
* Tener una cuenta en [Github](https://github.com)
* Haber seguido la [Guía de miguración de proyecto](https://github.com/DIE-SILVASE/pie_jukebox/wiki/Migrar-proyecto)

## 2. Como seguir la guía:

Para mostrar un caso de uso lo más real posible, las parejas de alumnos se dividirán en dos partes, por lo que:

* **[Alumno 1:](#31-pasos-para-el-alumno-1)** Realizará el archivo cabecera *demo.h*
* **Alumno 2:** Realizará el archivo de código fuente *demo.c*

La demo consistirá en realizar una función suma que toma 2 números como parámetros y como resultado devuelve un integer de 32 bits que será la suma de ambos números.

Además debemos recalcar que para evitar problemas dentro del software de control de versiones, ambos alumnos deberán trabajar en 2 archivos distintos. Esto evitará conflictos a la hora de unir cambios.

En caso de solo estar uno 

## 3.1 Pasos para el alumno 1:

El alumno 1, deberá crear un archivo cabecera llamado *demo.h* dentro de *common/include*, dentro, deberá:

1. Incluir &lt;inttypes.h&gt;
2. Definir la siguiente cabecera

```c
#include <inttypes.h>

int32_t suma(int32_t num1, int32_t num2);
```

Una vez acabado esto, vamos a subir nuestros cambios al software de control de versiones:

1. Abra la pestaña de control de versiones dentro de Visual Studio Code

![Icono de control de versiones en vscode](img/git_vscode.png)

2. Dentro, añada el archivo *demo.h* al control de versiones, haciendo click en el icono "+" que aparece cuando se desplaza con el cursor hacia el nombre del archivo, verá que el archivo cambia a la sección *staged changes*:

![Stage changes](img/stage_changes.png)

3. Los cambios ya se han añadido al commit, pero este no se ha registrado. Podríamos pensar que un commit es como un punto de guardado de nuestro código al que siempre podemos volver en caso de que haya cualquier problema en el desarrollo.

Para realizar un commit debemos añadir un mensaje que describa que cambios estamos realizando. En este caso podemos escribir *Added demo header file* y pulsar sobre el botón *Commit* para registrar el cambio. Es bastante aconsejable revisar el [Anexo 1](#anexo-1-consideraciones-a-la-hora-de-realizar-un-commit-en-git), que da algunos consejos a la hora de realizar un commit.

4. El commit ya se ha registrado en local, osea, en la base de datos de git de nuestro ordenador, sin embargo, no se ha registrado en GitHub. Para ello, podemos hacer click en el botón *Sync changes*, lo que sincronizará nuestros cambios con el servidor de GitHub, para que nuestro compañero pueda combrobarlos.

En este momento le podemos decir a nuestro compañero que hemos acabado y que puede sincronizar los cambios para ver nuestro trabajo.

## 3.2 Pasos para el alumno 2:

El alumno 2, deberá crear un archivo llamado *demo.c* dentro de *common/src*, en el deberá:

1. Incluir el archivo *demo.h* (vscode dará error ya que el alumno 1 está realizando esta parte)
2. Realizar el cuerpo del método suma implementando una resta (esto provocará que el test falle, pero lo solucionaremos en los siguientes pasos), el cuerpo tendrá la siguiente forma:

```c
#include "demo.h"

int32_t suma(int32_t num1, int32_t num2) {
    return num1 - num2;
}
```

Una vez acabado esto, vamos a subir nuestros cambios al software de control de versiones:

1. Abra la pestaña de control de versiones dentro de Visual Studio Code

![Icono de control de versiones en vscode](img/git_vscode.png)

2. Dentro, añada el archivo *demo.h* al control de versiones, haciendo click en el icono "+" que aparece cuando se desplaza con el cursor hacia el nombre del archivo, verá que el archivo cambia a la sección *staged changes*:

![Stage changes](img/stage_changes.png)

3. Los cambios ya se han añadido al commit, pero este no se ha registrado. Podríamos pensar que un commit es como un punto de guardado de nuestro código al que siempre podemos volver en caso de que haya cualquier problema en el desarrollo.

Para realizar un commit debemos añadir un mensaje que describa que cambios estamos realizando. En este caso podemos escribir *Added demo header file* y pulsar sobre el botón *Commit* para registrar el cambio. Es bastante aconsejable revisar el [Anexo 1](#anexo-1-consideraciones-a-la-hora-de-realizar-un-commit-en-git), que da algunos consejos a la hora de realizar un commit.

4. El commit ya se ha registrado en local, osea, en la base de datos de git de nuestro ordenador, sin embargo, no se ha registrado en GitHub. Para ello, podemos hacer click en el botón *Sync changes*, lo que sincronizará nuestros cambios con el servidor de GitHub, para que nuestro compañero pueda combrobarlos.

En este momento le podemos decir a nuestro compañero que hemos acabado y que puede sincronizar los cambios para ver nuestro trabajo.

## 4. Ejecución de los tests en GitHub:

Una vez que ambos integrantes han realizado los cambios y los han sincronizado con GitHub, podremos ver los nuevos archivos dentro del repositorio. Se ha proporcionado un archivo de test que comprueba la funcionalidad de la función suma. Los tests automatizados en GitHub se activan debido a diversas causas. En este caso el test se activa de forma manual o al realizar cambios en la rama *demo*, en nuestro caso vamos a ejecutar el test de forma manual.

Para ejecutar el test de forma manual nos desplazamos hacia la pestaña *actions*, hacemos click en *test-demo* y *run workflow*

![Imagen mostrando el proceso, hacer click en el botón verde llamado Run Workflow](img/run_action.png)

Veremos que el test falla mostrando una cruz roja. Esto se debe a que no hemos implementado la función correctamente, vamos a corregirla cambiando el signo menos por un signo más, cualquiera de los integrantes puede hacerlo, teniendo en cuenta que tenrá que registrar el cambio en el repositorio siguiendo el método utilizado anteriormente, podemos denominar al commit *fixed suma*

Si volvemos a ejecutar el test, esta vez veremos que nos sale un tick verde, indicando que la funcionalidad se ha implementado de forma exitosa.

## 5. Realizar un pull request a una rama estable:

Una vez que veamos que hemos llegado a un punto en la que hemos implementado una mejora importante (Una versión en SDGII), debemos realizar una pull request a la rama *stable*. Esto desencadena la ejecución de los tests automatizados, que comprobarán que todas la funcionalidades añadidas se ejecutan correctamente y podemos realizar los cambios a esta rama.

Mediante la ejecución de los tests atuomatizados nos aseguramos de que todas las funcionalidades agregadas a la rama *stable* funcionan aparentemente como debería y podemos tratar esta rama como *"segura"*, sirviendo como un punto de guardado mayor en el caso de que queramos disponer de la última versión ejecutable de una forma rápida.

Para ello nos desplazamos a *actions*, *new pull request*, seleccionamos la rama *stable* como base y *main* como compare. Ahora nos aparecerán los cambios entre ambas ramas. En nuestro caso aparecerán los archivos *demo* como cambios realizados:

![Pantalla de pull reques](img/pull_req.png)

Una vez ejecutados los tests, debería aparecer un check verde y un mensaje diciendo que las ramas se pueden unir. Cuando aparezca este mensaje, pulsamos sobre *Merge Pull Request*, estableciendo la rama *stable* en el último commit realizado de la rama *main*.

## Anexo 1: Consideraciones a la hora de realizar un commit en Git:

Los commits son una una herramienta muy potente, pero llevar el control de los cambios puede ser extremadamente engorroso si no tenemos algunas cosas en cuenta, vamos a proporcionar algunos consejos para realizar una gestión de commits lo más eficiente posible:

* Realizar un commit cada vez que realizamos un cambio que queremos registrar (creación de un método nuevo, característica funcional, archivo cabecera...)
* Realizar los mensajes de los commits en inglés. Es una buena práctica, ya que queremos que la mayor cantidad de gente posible pueda entender que cambios estamos realizando.
* Evitar establecer nombres genéricos como *minor changes*, *changes*, *added required changes*... y especificar que estamos cambiando, algunos ejemplos serían *Fixed bug in x*, *Added power saving capabilities*
* Agregar a cada commit cambios relacionados. En caso de que cambiemos varias cosas de una vez, se puede realizar un commit con unos archivos y otro con otros, ya que podemos seleccionar que archivos añadir a cada commit.

Aunque en esta demo no se especifica, en el caso de SDGII se debería crear una rama llamada *dev* para el desarrollo. En esta se registran cambios que puedan generar fallos en el código, cuando creamos que hemos probado suficiente nuestros cambios y no vemos errores, podemos unir esta rama *dev* con la rama *stable* a través de un pull request. Esto asegura que siempre tenemos una versión funcional en la recamara a la que siempre podemos volver. 