<div style="display: flex; justify-content: space-between; align-items: center;"><img src="img3/logoitt.png"><img src="img3/logoitt2.png"></div>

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

#### <center><u>**U4: PRÁCTICA 3 - GIT Y GITHUB**</u>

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

<p style="text-align: right;">01/diciembre/2026</p>

<br>
<br>
<br>

---

<br>

### **INTRODUCCIÓN**

<br>
<br>

En esta práctica continué trabajando con Git y GitHub, utilizando los conocimientos adquiridos en las prácticas anteriores. Aprendí a guardar cambios temporalmente, resolver conflictos de fusión, simular el trabajo colaborativo y realizar contribuciones a otros repositorios mediante Fork y Pull Request.

Durante el desarrollo de la práctica se presentaron algunos errores que me permitieron comprender mejor el funcionamiento de Git y la importancia de verificar los cambios antes de subirlos a un repositorio remoto. También aprendí a utilizar etiquetas para identificar diferentes versiones de un proyecto.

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

#### 1. Creación del repositorio practica3

Para comenzar, creé un nuevo repositorio en GitHub llamado `practica3`, utilizando como base el repositorio de las prácticas anteriores para conservar los archivos y el historial de commits.

Realicé la clonación del repositorio y configuré la dirección del nuevo repositorio remoto.

<br>

```bash
git clone https://github.com/lizeth-pixel/practicas1_2.git practica3
cd practica3
git remote set-url origin https://github.com/lizeth-pixel/practica3.git
git remote -v
git switch master
git push -u origin master
```

<br>

El comando `git clone` permite obtener una copia de un repositorio existente, mientras que `git remote set-url` permite modificar la dirección del repositorio remoto.

**Resultado obtenido:** Se obtuvo una copia del proyecto anterior conectada al nuevo repositorio llamado `practica3`.

<br>

<center><img src ="img3/01.jpeg" width="400"></center>
<center><img src ="img3/02.jpeg" width="400"></center>
<center><img src ="img3/03.jpeg" width="400"></center>

<br>
<br>
<br>
<br>

---

<br>

### Parte A. Guardar cambios a medias con `stash`

#### A.1. Verificación del estado inicial

Primero verifiqué que me encontraba en la rama principal y que el repositorio estaba actualizado.

<br>

```bash
git switch master
git pull
git status
```

<br>

El comando `git status` permite conocer el estado actual de los archivos del repositorio.

**Resultado obtenido:**

```text
nothing to commit, working tree clean
```

Esto indica que no existen cambios pendientes.

<br>

<center><img src ="img3/04.jpeg" width="400"></center>

<br>

#### A.2. Realización de un cambio incompleto

Agregué una nueva tarea al archivo `pendientes.md`, simulando un trabajo que todavía no estaba terminado.

<br>

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

<br>

El operador `>>` permite agregar contenido al final de un archivo sin eliminar la información existente.

**Resultado obtenido:** Git identificó el archivo `pendientes.md` como modificado.

c

## A.3. Guardar los cambios temporalmente

Utilicé el comando `git stash` para guardar los cambios sin necesidad de realizar un commit.

<br>

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

<br>

El parámetro `-m` permite asignar una descripción al trabajo guardado temporalmente.

**Resultado obtenido:** Los cambios quedaron almacenados en el stash y el directorio de trabajo quedó limpio.

<br>

<center><img src ="img3/06.jpeg" width="400"></center>

<br>

#### A.4. Atender un cambio urgente

Creé una nueva rama llamada `corrige-readme` para realizar una modificación urgente en el archivo `README.md`.

<br>

```bash
git switch -c corrige-readme
echo "Autor: Lizeth" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

<br>

El comando `git switch -c` permite crear una rama y cambiar hacia ella. Posteriormente, `git merge` permite integrar sus cambios en la rama principal.

**Resultado obtenido:** Se agregó el autor al archivo README y se integró la modificación en la rama `master`.

<br>

<center><img src ="img3/07.jpeg" width="400"></center>

<br>

#### A.5. Recuperar el trabajo guardado

Después de atender el cambio urgente, recuperé el trabajo que había guardado anteriormente.

<br>

```bash
git stash pop
git status
cat pendientes.md
git stash list
```

<br>

El comando `git stash pop` recupera los cambios guardados y, cuando se aplican correctamente, elimina la entrada del stash.

<br>

<center><img src ="img3/08.jpeg" width="400"></center>

<br>

Posteriormente registré y subí los cambios.

<br>

```bash
git add pendientes.md
git commit -m "Agrega tarea pendiente"
git push
git log --oneline
```

<br>

**Resultado obtenido:** Se recuperó la tarea que estaba incompleta y se registró mediante un commit.

<br>

<center><img src ="img3/09.jpeg" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>

---

### Parte B. Provocar y resolver un conflicto de fusión

#### B.1. Creación de las ramas

Para comprender cómo se generan los conflictos de fusión, creé dos ramas que modificarían la misma línea del archivo `pendientes.md`.

<br>

```bash
git switch master
git switch -c version-a
```

<br>

Modifiqué la primera línea del archivo mediante el comando `sed`.

<br>

```bash
sed -i '1c# Lista de pendientes version A' pendientes.md
cat pendientes.md
git add pendientes.md
git commit -m "Cambia titulo a version A"
```

<br>

Después creé una segunda rama desde `master`.

<br>

```bash
git switch master
git switch -c version-b
```

<br>

Modifiqué nuevamente el título, pero utilizando un contenido diferente.

<br>

```bash
sed -i '1c# Pendientes del proyecto version B' pendientes.md
cat pendientes.md
git add pendientes.md
git commit -m "Cambia titulo a version B"
```

<br>

El comando `sed` permite realizar modificaciones en archivos de texto directamente desde la terminal.

**Resultado obtenido:** Se crearon dos ramas con diferentes versiones del título del mismo archivo.

<br>

<center><img src ="img3/10.jpeg" width="400"></center>

<br>

#### B.2. Fusión de la primera rama

Regresé a la rama principal y fusioné la rama `version-a`.

<br>

```bash
git switch master
git merge version-a
```

<br>

**Resultado obtenido:** Se realizó una fusión de tipo Fast-forward, debido a que Git pudo integrar los cambios sin generar conflictos.

<br>

<center><img src ="img3/10.jpeg" width="400"></center>

<br>

## B.3. Generación del conflicto

Intenté fusionar la segunda rama.

<br>

```bash
git merge version-b
git status
cat pendientes.md
```

<br>

**Resultado obtenido:**

<br>

```text
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```

<br>

El conflicto ocurrió porque ambas ramas modificaron la misma línea del archivo con información diferente.

Git mostró las siguientes marcas dentro del archivo:

<br>

```text
<<<<<<< HEAD
# Lista de pendientes version A
=======
# Pendientes del proyecto version B
>>>>>>> version-b
```

<br>

Estas marcas permiten identificar las diferentes versiones del contenido.

<br>

| Marca | Descripción |
|---|---|
| `<<<<<<< HEAD` | Inicio de la versión actual. |
| `=======` | Separación entre las dos versiones. |
| `>>>>>>> version-b` | Final de la versión que se intenta fusionar. |

<br>

<center><img src ="img3/10.jpeg" width="400"></center>

<br>

## B.4. Resolución del conflicto

Para resolver el conflicto, sustituí las primeras cinco líneas del archivo por un nuevo título, conservando las tareas anteriores.

<br>

```bash
sed -i '1,5c# Lista de pendientes del proyecto' pendientes.md
cat pendientes.md
```

<br>

Posteriormente registré la solución.

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
```

<br>

<center><img src ="img3/11.jpeg" width="400"></center>

<br>

Finalmente eliminé las ramas que ya habían sido fusionadas y subí los cambios.

<br>

```bash
git branch -d version-a version-b
git push
git status
```

<br>

**Resultado obtenido:** El conflicto fue resuelto y ambas ramas quedaron integradas en el historial de la rama principal.

<br>

<center><img src ="img3/12.jpeg" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### Parte C. Simular colaboración: dos copias del mismo repositorio

#### C.1. Clonación de una segunda copia

Para simular el trabajo entre dos personas, utilicé una segunda copia del mismo repositorio en otra carpeta.

<br>

```bash
cd ..
git clone https://github.com/lizeth-pixel/practica3.git practica3-companera
cd practica3-companera
```

<br>

Esta carpeta representó el repositorio local de una compañera.

<br>

<center><img src ="img3/13.jpeg" width="400"></center>

<br>

## C.2. Realización de cambios desde la segunda copia

Agregué una nueva tarea desde la carpeta de la compañera.

<br>

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add pendientes.md
git commit -m "Compañera: agrega tarea de documentación"
git push
```

<br>

El objetivo fue simular que otra persona realizó y publicó cambios en el mismo proyecto.

<br>

<center><img src ="img3/14.jpeg" width="400"></center>

<br>

#### C.3. Consultar los cambios remotos

Regresé a mi repositorio original y consulté los últimos commits.

<br>

```bash
cd ../practica3
git log --oneline -3
```

<br>

Inicialmente no aparecía el commit de la compañera.

<br>

<center><img src ="img3/15.jpeg" width="400"></center>

<br>

Después ejecuté:

<br>

```bash
git fetch
git log --oneline master..origin/master
```

<br>

El comando `git fetch` descarga información del repositorio remoto sin integrar automáticamente los cambios en los archivos locales.

**Resultado obtenido:**

```text
ca22fdc Compañera: agrega tarea de documentación
```

<br>

<center><img src ="img3/16.jpeg" width="400"></center>

<br>

#### C.5. Integrar los cambios remotos

Utilicé el comando `git pull` para incorporar los cambios descargados.

<br>

```bash
git pull
cat pendientes.md
```

<br>

**Resultado obtenido:** La tarea agregada desde la segunda copia se incorporó al archivo de mi repositorio local.

<br>

<center><img src ="img3/17.jpeg" width="400"></center>

<br>

#### C.6. Provocar un push rechazado

Desde la carpeta de la compañera agregué otra tarea y la subí al repositorio remoto.

<br>

```bash
cd ../practica3-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add pendientes.md
git commit -m "Compañera: tarea 2"
git push
```

<br>

Después regresé a mi repositorio y agregué una tarea diferente sin descargar primero los cambios de la compañera.

<br>

```bash
cd ../practica3
echo "- Tarea mía 2" >> pendientes.md
git add pendientes.md
git commit -m "Agrega mi tarea 2"
git push
```

<br>

**Resultado obtenido:**

```text
! [rejected] master -> master (fetch first)
error: failed to push some refs
```

<br>

Git rechazó el envío porque el repositorio remoto contenía cambios que todavía no estaban integrados en mi copia local.

<br>

<center><img src ="img3/18.jpeg" width="400"></center>

<br>

#### C.7. Resolver el conflicto colaborativo

Para incorporar los cambios remotos mediante una fusión ejecuté:

<br>

```bash
git pull --no-rebase
```

<br>

Se generó un conflicto porque ambas copias habían agregado información al final del mismo archivo.

<br>

```text
CONFLICT (content): Merge conflict in pendientes.md
```

<br>

Revisé el contenido y eliminé las marcas del conflicto, conservando las tareas de ambas personas.

<br>

```bash
cat pendientes.md
sed -i '/^<<<<<<< /d; /^=======$/d; /^>>>>>>> /d' pendientes.md
cat pendientes.md
```

<br>

Las tareas que debían conservarse fueron:

<br>

```text
- Tarea mía 2
- Tarea de la compañera 2
```

<br>

<center><img src ="img3/19.jpeg" width="400"></center>

<br>

Posteriormente registré la solución.

<br>

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
git log --oneline --graph
git status
```

<br>

**Resultado obtenido:** Se resolvió el conflicto y se integraron los commits realizados desde ambas copias del repositorio.

<br>

<center><img src ="img3/20.jpeg" width="400"></center>

<br>

<center><img src ="img3/21.jpeg" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### Parte D. Fork y Pull Request

#### D.1. Creación de un Fork

Ingresé al repositorio de demostración de GitHub llamado `Spoon-Knife`.

https://github.com/octocat/Spoon-Knife

Seleccioné la opción **Fork** y posteriormente **Create fork** para crear una copia del repositorio en mi cuenta de GitHub.

Un Fork permite obtener una copia de un proyecto ajeno para realizar modificaciones sin afectar directamente al repositorio original.

**Resultado obtenido:** Se creó una copia del repositorio Spoon-Knife en mi cuenta.

<br>

<center><img src ="img3/22.jpeg" width="400"></center>

<br>

<center><img src ="img3/23.jpeg" width="400"></center>

<br>

<center><img src ="img3/24.jpeg" width="400"></center>

<br>

### D.2. Clonación del Fork

Desde la terminal salí de la carpeta `practica3` y cloné mi Fork.

<br>

```bash
cd ..
git clone https://github.com/lizeth-pixel/Spoon-Knife.git
cd Spoon-Knife
```

<br>

**Resultado obtenido:** Se descargaron los archivos del repositorio Spoon-Knife en mi computadora.

<br>

<center><img src ="img3/25.jpeg" width="400"></center>

<br>

#### D.3. Configuración del repositorio upstream

Agregué el repositorio original como un segundo remoto llamado `upstream`.

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

Se identificaron los siguientes repositorios remotos:

| Remoto | Descripción |
|---|---|
| origin | Mi Fork de Spoon-Knife. |
| upstream | Repositorio original de Octocat. |

**Resultado obtenido:** Ambos repositorios remotos quedaron configurados correctamente.

<br>

<center><img src ="img3/25.jpeg" width="400"></center>

<br>

#### D.4. Creación de una contribución

Creé una rama llamada `mi-primera-contribucion` para realizar una modificación.

<br>

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy Lizeth y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

<br>

El archivo `saludo.txt` contiene un mensaje de presentación como parte de la contribución.

**Resultado obtenido:** Se creó y publicó una nueva rama en mi Fork de GitHub.

<br>

<center><img src ="img3/26.jpeg" width="400"></center>

<br>

## D.5. Pull Request

Desde GitHub seleccioné la rama `mi-primera-contribucion` y presioné la opción **Contribuir**, seguida de **Abrir solicitud de extracción**.

La configuración utilizada para preparar la solicitud fue:

| Campo | Valor |
|---|---|
| Repositorio base | octocat/Spoon-Knife |
| Rama base | main |
| Repositorio de origen | lizeth-pixel/Spoon-Knife |
| Rama de comparación | mi-primera-contribucion |

<br>

Un Pull Request permite solicitar la revisión e incorporación de los cambios realizados en un proyecto.

En este caso no es necesario que el propietario del repositorio original fusione la contribución, ya que se trata de una práctica.

<br>

<center><img src ="img3/27.jpeg" width="400"></center>

<br>

<center><img src ="img3/28.jpeg" width="400"></center>

<br>

#### D.6. Actualización del Fork

Consulté las ramas disponibles.

```bash
git branch -a
```

Identifiqué que la rama principal del repositorio Spoon-Knife se llama `main`, por lo que utilicé ese nombre en lugar de `master`.

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

Estos comandos permiten mantener actualizado el Fork con los cambios del repositorio original.

<br>

<center><img src ="img3/29.jpeg" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### Parte E. Etiquetas (tags) para marcar versiones

#### E.1. Creación de la etiqueta v1.0

Regresé al repositorio de la práctica 3.

<br>

```bash
cd ../practica3
git switch master
```

<br>

Creé una etiqueta anotada para identificar la primera versión estable del proyecto.

<br>

```bash
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```

<br>

El comando `git tag` permite identificar commits importantes mediante etiquetas.

El parámetro `-a` permite crear una etiqueta anotada y `-m` permite agregar un mensaje descriptivo.

**Resultado obtenido:**

```text
[new tag] v1.0 -> v1.0
```

La etiqueta fue publicada correctamente en GitHub.

<br>

<center><img src ="img3/30.jpeg" width="400"></center>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### Actividad final

#### 1. Creación de la rama final

Para aplicar los conocimientos adquiridos durante la práctica, creé una nueva rama llamada `final`.

<br>

```bash
git switch master
git pull
git switch -c final
```

<br>

**Resultado obtenido:** Se creó una rama independiente para realizar las modificaciones finales.

<br>

<center><img src ="img3/31.jpeg" width="400"></center>

<br>

#### 2. Modificación de tres archivos

Realicé modificaciones en tres archivos diferentes, registrando un commit por cada uno.

#### Archivo README.md

<br>

```bash
echo "Práctica final de Git y GitHub" >> README.md
git add README.md
git commit -m "Actualiza descripción del proyecto"
```

<br>

<center><img src ="img3/32.jpeg" width="400"></center>

<br>

#### Archivo pendientes.md

<br>

```bash
echo "- Completar práctica final" >> pendientes.md
git add pendientes.md
git commit -m "Agrega pendiente final"
```

<br>

<center><img src ="img3/33.jpeg" width="400"></center>

<br>

#### Archivo notas.md

<br>

```bash
echo "# Notas finales de Git" > notas.md
git add notas.md
git commit -m "Agrega notas finales"
```

<br>

Consulté los tres commits realizados.

<br>

```bash
git log --oneline -3
```

<br>

**Resultado obtenido:** Se registraron tres commits independientes correspondientes a las modificaciones de cada archivo.

<br>

<center><img src ="img3/34.jpeg" width="400"></center>

<br>

#### 3. Generación de un conflicto final

Creé una rama adicional llamada `conflicto-final`.

<br>

```bash
git switch -c conflicto-final
```

<br>

Modifiqué la primera línea del archivo `notas.md`.

<br>

```bash
sed -i '1c# Notas de la rama secundaria' notas.md
cat notas.md
git add notas.md
git commit -m "Modifica título en rama secundaria"
```

<br>

<center><img src ="img3/35.jpeg" width="400"></center>

<br>

Regresé a la rama `final` y modifiqué la misma línea con un contenido diferente.

<br>

```bash
git switch final
sed -i '1c# Notas de la rama final' notas.md
cat notas.md
git add notas.md
git commit -m "Modifica título en rama final"
```

<br>

<center><img src ="img3/36.jpeg" width="400"></center>

<br>

Posteriormente intenté fusionar ambas ramas.

<br>

```bash
git merge conflicto-final
git status
cat notas.md
```

<br>

**Resultado obtenido:** Se generó un conflicto de fusión debido a que ambas ramas modificaron el mismo título.

<br>

<center><img src ="img3/37.jpeg" width="400"></center>

<br>

#### 4. Resolución del conflicto final

Como el archivo únicamente contenía el título y las marcas del conflicto, sustituí su contenido por un nuevo título.

<br>

```bash
echo "# Notas finales del proyecto" > notas.md
cat notas.md
git add notas.md
git commit -m "Resuelve conflicto final"
```

<br>

**Resultado obtenido:** Se resolvió el conflicto y se registró un commit de fusión.

<br>

<center><img src ="img3/38.jpeg" width="400"></center>

<br>

#### 5. Uso de stash para atender una urgencia

Agregué una nueva nota y guardé temporalmente los cambios.

<br>

```bash
echo "- Repasar comandos de Git" >> notas.md
git stash push -m "Notas pendientes"
git stash list
git switch master
```

<br>

<center><img src ="img3/39.jpeg" width="400"></center>

<br>

Desde la rama principal realicé una modificación urgente, creando un archivo llamado `estado.txt`.

<br>

```bash
echo "Estado: proyecto en revisión" > estado.txt
git add estado.txt
git commit -m "Agrega estado del proyecto"
git push
```

<br>

<center><img src ="img3/40.jpeg" width="400"></center>

<br>

Después regresé a la rama `final` para recuperar los cambios guardados.

```bash
git switch final
git stash pop
git add notas.md
git commit -m "Completa notas pendientes"
git stash list
```

**Resultado obtenido:** Se recuperaron correctamente los cambios del archivo `notas.md`, se registró el commit y el stash quedó vacío.

<br>

<center><img src ="img3/41.jpeg" width="400"></center>

<br>

#### 6. Pull Request final

Subí la rama `final` al repositorio remoto.

<br>

```bash
git push -u origin final
```

<br>

<center><img src ="img3/42.jpeg" width="400"></center>

<br>

Desde GitHub utilicé las opciones de Pull Request para integrar el trabajo realizado en la rama principal.

La configuración fue:

| Campo | Valor |
|---|---|
| Rama base | master |
| Rama de comparación | final |
| Título | Actividad final de Git y GitHub |

La fusión permite incorporar los cambios de la rama `final` al proyecto principal.

<br>

<center><img src ="img3/43.jpeg" width="400"></center>

<br>

<center><img src ="img3/44.jpeg" width="400"></center>

<br>

<center><img src ="img3/45.jpeg" width="400"></center>

<br>

<center><img src ="img3/46.jpeg" width="400"></center>

<br>

#### 7. Creación de la etiqueta v1.1

Regresé a la rama principal y actualicé el repositorio local.

<br>

```bash
git switch master
git pull
```

<br>

Creé la etiqueta correspondiente a la versión final de la práctica.

<br>

```bash
git tag -a v1.1 -m "Versión final de la práctica 3"
git push origin v1.1
git tag
```

<br>

**Resultado obtenido:**

```text
v1.0
v1.1
```

Se identificaron correctamente las dos versiones del proyecto mediante etiquetas.

<br>

<center><img src ="img3/47.jpeg" width="400"></center>

<br>

#### 8. Verificación final del repositorio

Para comprobar el resultado de toda la práctica, consulté el historial y el estado del repositorio.

<br>

```bash
git log --oneline --graph
git status
git tag
git log --oneline -5
```

<br>

El estado final obtenido fue:

```text
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

También se observó que la etiqueta `v1.1` se encontraba asociada al último commit de la rama principal.

**Resultado obtenido:** El repositorio local quedó actualizado y sin cambios pendientes. El historial conserva los commits, las fusiones y las modificaciones realizadas durante la práctica.

<br>

<center><img src ="img3/48.jpeg" width="400"></center>

<br>

<center><img src ="img3/49.jpeg" width="400"></center>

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

Durante esta práctica pude reforzar mis conocimientos sobre Git y GitHub, además de aprender nuevos comandos y herramientas que desconocía. Aprendí a guardar cambios temporalmente utilizando stash, resolver conflictos entre ramas, trabajar con diferentes copias de un mismo repositorio y realizar contribuciones mediante Fork y Pull Request.

Al realizar la práctica tuve algunas dificultades, principalmente al modificar los archivos desde la terminal, resolver los conflictos de fusión y conectar los repositorios correctamente. Sin embargo, pude identificar los errores y solucionarlos, lo que me ayudó a comprender mejor el funcionamiento de cada comando.

También aprendí a utilizar etiquetas para identificar las diferentes versiones de un proyecto y comprendí la importancia de mantener actualizado un repositorio antes de subir nuevos cambios.