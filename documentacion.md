<div style="display: flex; justify-content: space-between; align-items: center;"><img src="img/logoitt.png"><img src="img/logoitt2.png"></div>

<br>
<br>
<br>
<br>

# <center>**TECNOLÓGICO NACIONAL DE MÉXICO**
## <center>**INSTITUTO TECNOLÓGICO DE MILPA ALTA II**

<br>

### <center>INGENIERIA EN SISTEMAS  COMPUTACIONALES
### <center>SEMESTRE: 5

<br>

### <center>FUNDAMENTOS DE INGENIERIA DE SOFTWARE
### <center>BOLLAS PAREDES DIEGO ALBERTO

<br>

#### <center><u>**U4: PRÁCTICAS 1 Y 2: GIT Y GITHUB**</u>

<br>

#### <center> MARTINEZ VELASCO LIZETH
#### <center>NO.C. 241190035

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

<p style="text-align: right;">30/noviembre/2026</p>

<br>
<br>
<br>

---

<br>

### **INTRODUCCIÓN**

<br>
<br>

En estas prácticas se aborda el uso de Git y GitHub como herramientas para el control de versiones y la administración de proyectos de software.

Git permite llevar un registro de las modificaciones realizadas en los archivos de un proyecto, mientras que GitHub permite almacenar los repositorios en internet y facilita el trabajo colaborativo.

Durante el desarrollo de estas prácticas se utilizaron diferentes comandos para crear un repositorio local, registrar cambios mediante commits, consultar el historial, conectar un repositorio con GitHub, trabajar con ramas y realizar la fusión de cambios mediante un Pull Request.

El propósito de estas actividades es comprender el funcionamiento de estas herramientas y adquirir conocimientos que puedan aplicarse posteriormente en el desarrollo de proyectos de software.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

<br>

### **DESARROLLO**

<br>

#### Configuración inicial de Git

Antes de comenzar con las prácticas, se verificó que Git estuviera instalado correctamente mediante el siguiente comando:

```bash
git --version
```

Este comando permite consultar la versión de Git instalada en el equipo.

<br>

<center><img src ="img/versiongit.png" width="400"></center>

<br>
<br>

---

### Práctica 1: Tu primer repositorio, de local a GitHub

<br>

#### Objetivo

Crear un repositorio local, guardar diferentes versiones de los archivos mediante commits, consultar el historial de cambios y publicar el proyecto en GitHub.

<br>

#### Paso 1. Creación de la carpeta e inicialización del repositorio

Se creó una carpeta destinada a almacenar los archivos correspondientes a las prácticas.

<br>

<center><img src ="img/repositorio.png" width="400"></center>

<br>

Descripción de los comandos:

- `mkdir`: permite crear una carpeta.
- `cd`: permite acceder a un directorio.
- `git init`: inicializa un repositorio local de Git.

Al ejecutar `git init`, se genera una carpeta oculta llamada `.git`, en la cual se almacena la información relacionada con el control de versiones del proyecto.

<br>

#### Paso 2. Revisión del estado del repositorio

<br>

Se ejecutó el siguiente comando:

<br>

<center><img src ="img/estadoinicial.png" width="400"></center>

<br>

Este comando permite conocer el estado actual del repositorio, identificar la rama activa y visualizar los archivos modificados o pendientes de guardar.

**Resultado:** Se mostró la rama `master` y el mensaje `No commits yet`, indicando que todavía no existían commits.

<br>

#### Paso 3. Creación del primer archivo

Se creó un archivo llamado `pendientes.md` utilizando el comando `echo`.

<br>

<center><img src ="img/archivosinse.png" width="400"></center>

<br>

El operador `>` permite redireccionar la salida del comando hacia un archivo, creándolo si no existe.

**Resultado:** El archivo apareció en color rojo dentro de la sección `Untracked files`, indicando que todavía no estaba siendo rastreado por Git.

<br>

#### Paso 4. Incorporación del archivo al staging area

Para preparar el archivo antes de registrar los cambios se ejecutó:

<br>

<center><img src ="img/archivoprepa.png" width="400"></center>

<br>

El comando `git add` incorpora el archivo al área de preparación, también conocida como staging area.

**Resultado:** El archivo apareció en color verde dentro de la sección `Changes to be committed`, indicando que estaba preparado para formar parte del siguiente commit.

<br>

### Creación del primer commit

<br>

<center><img src ="img/primercom.png" width="400"></center>

<br>

El comando `git commit` permite registrar una versión de los cambios preparados. La opción `-m` permite agregar un mensaje descriptivo.

**Resultado:** Se registró la primera versión del archivo dentro del historial del repositorio.

<br>

#### Paso 5. Modificación del archivo y segundo commit

Se agregaron dos tareas al archivo `pendientes.md`.

<br>

<center><img src ="img/diferencias.png" width="400"></center>

<br>

El operador `>>` permite agregar contenido al final de un archivo sin eliminar la información existente.

Posteriormente, se revisaron las modificaciones mediante:

```bash
git diff
```

Este comando permite visualizar las diferencias entre el contenido actual del archivo y su versión registrada, cuando los cambios todavía no han sido preparados.

**Resultado:** Se visualizaron las nuevas líneas agregadas, identificadas mediante el símbolo `+`.

Para guardar las modificaciones se utilizaron los siguientes comandos:

<br>

<center><img src ="img/segundocom.png" width="400"></center>

<br>

El punto utilizado en `git add .` indica que se deben preparar los cambios correspondientes al directorio actual.

**Resultado:** Se registró un segundo commit con las modificaciones realizadas.

<br>

#### Paso 6. Creación del archivo README.md

Se creó un archivo README.md para proporcionar una descripción general del proyecto.

<br>

<center><img src ="img/tercercom.png" width="400"></center>

<br>

El archivo README.md se utiliza comúnmente para presentar información relacionada con un proyecto, como su descripción, objetivos e instrucciones.

**Resultado:** Se creó un tercer commit que contiene el archivo README.md.

<br>

#### Paso 7. Consulta del historial de commits

Para consultar los cambios registrados se utilizó:

<br>

<center><img src ="img/historial.png" width="400"></center>

<br>

El comando `git log` permite consultar el historial de commits. La opción `--oneline` presenta cada commit de manera resumida, mostrando su identificador y mensaje.

**Resultado:** Se visualizaron los tres commits realizados:

- Agrega README.
- Agrega dos tareas a la lista.
- Crea lista de pendientes.

Los commits se muestran desde el más reciente hasta el más antiguo.

<br>

#### Paso 8. Creación del repositorio en GitHub

Se ingresó a la plataforma GitHub para crear un repositorio remoto.

El procedimiento consistió en:

1. Iniciar sesión en GitHub.
2. Seleccionar la opción New repository.
3. Escribir el nombre `practicas1_2`.
4. Configurar la visibilidad del repositorio.
5. Crear el repositorio sin archivos iniciales.

<br>

<center><img src ="img/creacion.png" width="400"></center>

<br>

#### Paso 9. Conexión del repositorio local con GitHub

Para establecer la conexión entre ambos repositorios se utilizaron los siguientes comandos:

<br>

<center><img src ="img/conexion.png" width="400"></center>

<br>

Descripción de los comandos:

- `git remote add origin`: establece la dirección del repositorio remoto.
- `git remote -v`: muestra los repositorios remotos configurados.
- `git branch -M master`: establece el nombre de la rama principal como master.
- `git push`: envía los commits locales al repositorio remoto.
- `-u`: establece la relación de seguimiento entre la rama local y la remota.

**Resultado:** Los archivos y commits del repositorio local fueron publicados en GitHub.

<br>

<center><img src ="img/publicados.png" width="400"></center>

<br>

#### Paso 10. Creación del archivo .gitignore

Como actividad adicional, se creó un archivo `.gitignore` para indicar qué archivos y carpetas no deben ser rastreados por Git.

<br>

<center><img src ="img/giti.png" width="400"></center>

<br>

Las reglas establecidas fueron:

- `*.log`: ignora los archivos con extensión .log.
- `secretos/`: ignora la carpeta llamada secretos.

**Resultado:** El archivo prueba.log no apareció entre los archivos sin seguimiento, debido a las reglas establecidas.

Posteriormente, se guardó y publicó el archivo `.gitignore`.

<br>

<center><img src ="img/funcionamiento.png" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>



---

### Práctica 2: Ramas y Pull Request

<br>

#### Objetivo

Comprender el funcionamiento de las ramas en Git, realizar modificaciones independientes, publicar los cambios en GitHub, crear un Pull Request y fusionar las modificaciones con la rama principal.

<br>

#### Paso 1. Actualización del repositorio local

Antes de realizar nuevas modificaciones, se verificó que la rama principal estuviera actualizada.

<br>

<center><img src ="img/actualizacion.png" width="400"></center>

<br>

El comando `git switch` permite cambiar entre ramas, mientras que `git pull` permite obtener e integrar los cambios del repositorio remoto.

**Resultado:** Se verificó que la rama principal estuviera actualizada.

<br>

## Paso 2. Creación de una nueva rama

Se creó una rama llamada `agrega-seccion-metas`.

<br>

<center><img src ="img/rama.png" width="400"></center>

<br>

La opción `-c` permite crear una nueva rama y cambiar automáticamente hacia ella.

El comando `git branch` muestra las ramas existentes dentro del repositorio.

**Resultado:** Se visualizaron las ramas master y agrega-seccion-metas. El asterisco indicó la rama activa.

<br>

#### Paso 3. Modificación del archivo README.md

Dentro de la nueva rama se agregó una sección de metas al archivo README.md.

<br>

<center><img src ="img/metas.png" width="400"></center>

<br>

Posteriormente, se revisaron y registraron los cambios.

<br>

<center><img src ="img/modificacion.png" width="400"></center>

<br>

**Resultado:** Se registró un commit con las modificaciones realizadas exclusivamente en la rama secundaria.

<br>

#### Paso 4. Comparación entre las ramas

Para comprobar que las modificaciones no afectaron directamente a la rama principal, se ejecutaron los siguientes comandos:

<br>

<center><img src ="img/contenido.png" width="400"></center>

<br>

El comando `cat` permite visualizar el contenido de un archivo desde la terminal.

**Resultado:** El archivo README.md de la rama master no contenía la sección de metas.

<br>

Posteriormente, se regresó a la rama secundaria.

<br>

<center><img src ="img/ramase.png" width="400"></center>

<br>

**Resultado:** Se visualizó el archivo README.md con la sección de metas.

Esto permitió comprobar que las ramas pueden mantener versiones diferentes de los archivos de un proyecto.

<br>

#### Paso 5. Publicación de la rama en GitHub

Para publicar la nueva rama se ejecutó:

<br>

<center><img src ="img/ramapu.png" width="400"></center>

<br>

**Resultado:** La rama secundaria y sus modificaciones fueron enviadas al repositorio remoto.

<br>

#### Paso 6. Creación del Pull Request

Desde la plataforma GitHub se creó una solicitud de incorporación de cambios, conocida como Pull Request.

El procedimiento consistió en:

1. Ingresar al repositorio en GitHub.
2. Seleccionar Compare & pull request.
3. Establecer master como rama base.
4. Seleccionar agrega-seccion-metas como rama de comparación.
5. Agregar el título "Agrega sección de metas".
6. Escribir una descripción de las modificaciones.
7. Seleccionar Create pull request.

Posteriormente, se revisó la sección Files changed para visualizar las modificaciones propuestas.

**Resultado:** Se creó una solicitud para incorporar los cambios de la rama secundaria a la rama principal.

<br>

<center><img src ="img/creacion.png" width="400"></center>

<br>

#### Paso 7. Fusión de las ramas

Para incorporar las modificaciones a la rama principal se seleccionaron las opciones:

- Merge pull request.
- Confirm merge.

La operación merge permite integrar los cambios realizados en una rama dentro de otra.

**Resultado:** Las modificaciones de la rama agrega-seccion-metas fueron incorporadas a la rama master.

<br>

#### Paso 8. Actualización del repositorio local

Después de realizar la fusión en GitHub, se actualizó el repositorio local.

<br>

<center><img src ="img/eliminacion.png" width="400"></center>

<br>

El comando `git branch -d` permite eliminar una rama local cuando sus modificaciones ya fueron integradas.

**Resultado:** Se actualizó la rama master, se visualizaron los nuevos commits y se eliminó la rama secundaria local.

<br>

#### Paso 9. Restauración de cambios mediante git restore

Para conocer cómo deshacer modificaciones que todavía no han sido registradas mediante un commit, se agregó un texto incorrecto.

<br>

<center><img src ="img/equivocado.png" width="400"></center>

<br>

Posteriormente, se utilizó:

<br>

<center><img src ="img/restore.png" width="400"></center>

<br>

El comando `git restore` permite descartar modificaciones locales de un archivo que todavía no han sido preparadas.

**Resultado:** Se eliminó el texto equivocado y se recuperó el contenido anterior del archivo.

El mensaje `nothing to commit, working tree clean` indica que no existen cambios pendientes de registrar.

<br>

#### Paso 10. Reversión de cambios mediante git revert

Se realizó nuevamente una modificación incorrecta, pero en esta ocasión se registró mediante un commit.

<br>

<center><img src ="img/equivocadocom.png" width="400"></center>

<br>

Para deshacer el commit se utilizó:

<br>

<center><img src ="img/deshacer.png" width="400"></center>

<br>

La palabra `HEAD` hace referencia a la posición actual dentro del historial de Git.

El comando `git revert` genera un nuevo commit que revierte las modificaciones realizadas en un commit anterior, sin eliminarlo del historial.

Posteriormente, se verificaron los resultados.

<br>

<center><img src ="img/verificacion.png" width="400"></center>

<br>

**Resultado:** Se generó un nuevo commit de reversión y se eliminó el texto equivocado del archivo, conservando ambos movimientos dentro del historial.

<br>

Finalmente, se enviaron los cambios al repositorio remoto.

<br>

<center><img src ="img/repositoriore.png" width="400"></center>

<br>

<center><img src ="img/final.png" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


---

<br>

### **CONCLUSIÓN**

<br>
<br>

Durante la realización de estas prácticas aprendí a utilizar Git y GitHub para llevar un control de las modificaciones realizadas dentro de un proyecto.

Comprendí cómo crear un repositorio local, registrar cambios mediante commits y subir los archivos a GitHub. También aprendí a trabajar con diferentes ramas, lo cual permite realizar modificaciones sin afectar directamente la versión principal del proyecto.

Otro aspecto importante fue conocer la diferencia entre git restore y git revert, ya que ambos permiten corregir errores, pero funcionan de manera diferente dependiendo de si los cambios ya fueron registrados mediante un commit.

Considero que estas herramientas son importantes para mi formación como estudiante de Ingeniería en Sistemas Computacionales, debido a que facilitan la organización de los proyectos, el trabajo en equipo y el seguimiento de los cambios realizados durante el desarrollo de software.