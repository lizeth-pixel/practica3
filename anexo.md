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

#### <center><u>**ANEXO: PRÁCTICAS 1 Y 2: GIT Y GITHUB**</u>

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

## 1. Git

Git es un sistema de control de versiones distribuido que permite registrar y administrar las modificaciones realizadas en los archivos de un proyecto.

Su función principal es mantener un historial de cambios, permitiendo recuperar versiones anteriores, corregir errores y trabajar de manera colaborativa.

## 2. GitHub

GitHub es una plataforma en línea que permite almacenar y administrar repositorios que utilizan Git.

Facilita la colaboración entre desarrolladores, la publicación de proyectos y la revisión de modificaciones realizadas por diferentes usuarios.

## 3. Sistema de control de versiones

Es una herramienta que permite registrar los cambios realizados en uno o varios archivos a lo largo del tiempo.

Su finalidad es mantener un historial de modificaciones, recuperar versiones anteriores y facilitar la colaboración entre diferentes personas.

Git es un ejemplo de un sistema de control de versiones distribuido.

## 4. Repositorio

Un repositorio es un espacio donde se almacenan los archivos de un proyecto junto con su historial de modificaciones.

Existen dos tipos principales:

- **Repositorio local:** se encuentra almacenado en la computadora del usuario.
- **Repositorio remoto:** se encuentra alojado en un servidor o plataforma en internet, como GitHub.

## 5. Directorio .git

Es una carpeta oculta que se genera automáticamente al inicializar un repositorio mediante el comando:

```bash
git init
```

Contiene la información necesaria para el funcionamiento de Git, como el historial de commits, las ramas y la configuración del repositorio.

Eliminar esta carpeta provoca la pérdida de la información local del control de versiones.

## 6. Commit

Un commit es un registro de los cambios preparados dentro de un repositorio en un momento determinado.

Cada commit contiene información como:

- Identificador único.
- Nombre del autor.
- Fecha de creación.
- Mensaje descriptivo.
- Referencia al estado de los archivos registrados.

Ejemplo:

```bash
git commit -m "Agrega README"
```

## 7. Hash

Un hash es un identificador generado mediante una función matemática que permite identificar los objetos almacenados en Git, incluyendo los commits.

Cada commit cuenta con un identificador que permite localizarlo dentro del historial.

Para visualizar los identificadores abreviados se utiliza:

```bash
git log --oneline
```

## 8. Staging area

El staging area, también conocido como área de preparación, es una zona intermedia donde se seleccionan los cambios que serán incluidos en el siguiente commit.

Para agregar un archivo a esta área se utiliza:

```bash
git add pendientes.md
```

El staging area permite seleccionar qué modificaciones se desean registrar.

## 9. Working directory

El working directory o directorio de trabajo es el espacio donde se encuentran los archivos del proyecto que el usuario puede crear, editar o eliminar.

Las modificaciones realizadas en este directorio no se registran automáticamente en el historial de Git.

Para registrarlas es necesario prepararlas mediante git add y posteriormente realizar un commit.

## 10. Branch o rama

Una rama es una línea de desarrollo independiente dentro de un repositorio.

Permite realizar modificaciones sin afectar directamente otras ramas del proyecto.

Ejemplo:

```bash
git switch -c agrega-seccion-metas
```

Las ramas son útiles para desarrollar nuevas funcionalidades, corregir errores y realizar pruebas.

## 11. Master y Main

Master y main son nombres utilizados comúnmente para identificar la rama principal de un repositorio.

En las prácticas realizadas se utilizó la rama master.

Actualmente, muchos repositorios nuevos utilizan main como nombre predeterminado.

Ambos nombres pueden cumplir la misma función dentro de un proyecto.

## 12. Merge

Merge es una operación que permite integrar los cambios realizados en una rama dentro de otra.

Por ejemplo:

```bash
git merge agrega-seccion-metas
```

Esta operación facilita la incorporación de nuevas funcionalidades a la rama principal del proyecto.

## 13. Pull Request

Un Pull Request es una solicitud que permite proponer la incorporación de modificaciones de una rama a otra dentro de plataformas como GitHub.

Mediante un Pull Request es posible:

- Revisar los cambios realizados.
- Comparar diferentes ramas.
- Realizar comentarios.
- Aprobar modificaciones.
- Fusionar los cambios.

Es una herramienta importante para el trabajo colaborativo.

## 14. Merge conflict

Un conflicto de fusión ocurre cuando Git no puede combinar automáticamente determinadas modificaciones realizadas en diferentes ramas.

Por ejemplo, cuando dos usuarios modifican de manera incompatible la misma línea de un archivo.

Para resolverlo es necesario revisar las diferencias, seleccionar el contenido correcto y registrar la solución.

## 15. Origin

Origin es el nombre que normalmente se asigna al repositorio remoto principal de un proyecto.

Se puede establecer mediante el comando:

```bash
git remote add origin URL_DEL_REPOSITORIO
```

Para consultar los repositorios remotos configurados se utiliza:

```bash
git remote -v
```

## 16. HEAD

HEAD es una referencia que indica la posición actual dentro del historial de Git.

Generalmente apunta a la rama activa y, mediante ella, al commit más reciente de dicha rama.

Por ejemplo:

```bash
git revert HEAD
```

Este comando permite revertir las modificaciones del commit actual.

## 17. Archivo README.md

Es un archivo de documentación utilizado para presentar información general sobre un proyecto.

Puede contener:

- Nombre del proyecto.
- Descripción.
- Objetivos.
- Instrucciones de instalación.
- Instrucciones de uso.
- Información de los desarrolladores.

GitHub muestra automáticamente el contenido del README cuando se encuentra en una ubicación reconocida del repositorio.

## 18. Archivo .gitignore

Es un archivo de configuración que permite indicar qué archivos o carpetas sin seguimiento deben ser ignorados por Git.

Ejemplo:

```text
*.log
secretos/
.env
```

En este ejemplo se ignoran los archivos con extensión .log, la carpeta secretos y los archivos llamados .env.

Su finalidad es evitar que archivos innecesarios, temporales o confidenciales sean incorporados al repositorio.


## 19. SSH

SSH significa Secure Shell.

Es un protocolo que permite establecer conexiones seguras entre equipos mediante mecanismos de cifrado y autenticación.

GitHub permite utilizar claves SSH para autenticar a los usuarios y realizar operaciones con repositorios remotos.

## 20. Token de acceso personal

Un token de acceso personal, también conocido como Personal Access Token o PAT, es una credencial que permite autenticar determinadas operaciones realizadas en GitHub.

Puede utilizarse en lugar de la contraseña tradicional al realizar operaciones de Git mediante HTTPS.

Los tokens deben mantenerse protegidos y no deben publicarse dentro de un repositorio.

## 21. LF y CRLF

LF y CRLF son caracteres utilizados para representar los saltos de línea dentro de archivos de texto.

- **LF (Line Feed):** se utiliza principalmente en sistemas Linux y macOS.
- **CRLF (Carriage Return + Line Feed):** se utiliza tradicionalmente en Windows.

Durante la realización de la primera práctica apareció una advertencia similar a la siguiente:

```text
LF will be replaced by CRLF
```

Esta advertencia indica que Git puede convertir los saltos de línea del archivo de acuerdo con su configuración.

No representa necesariamente un error y permite continuar trabajando con el repositorio.