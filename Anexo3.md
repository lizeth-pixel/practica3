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

#### <center><u>**U4: ANEXO - PRÁCTICA 3 - GIT Y GITHUB**</u>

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

## 1. Stash

Stash es una herramienta de Git que permite guardar temporalmente los cambios que todavía no se han registrado mediante un commit.

Es útil cuando se necesita interrumpir una actividad para atender otra tarea sin perder el trabajo realizado.

## 2. Conflicto de fusión (Merge Conflict)

Un conflicto de fusión ocurre cuando Git no puede combinar automáticamente los cambios realizados en diferentes ramas.

Esto puede suceder cuando dos personas modifican la misma línea de un archivo con información diferente.

Git solicita al usuario que decida qué información debe conservarse.

## 3. HEAD

HEAD es una referencia de Git que normalmente señala la rama actual y, a través de ella, el commit en el que se está trabajando.

Permite identificar la posición actual dentro del historial del repositorio.

## 4. Fast-forward

Fast-forward es un tipo de fusión que ocurre cuando Git puede integrar los cambios de una rama simplemente adelantando la referencia de la rama actual. En este caso no es necesario crear un commit de fusión adicional.

## 5. Git merge --abort

Este comando permite cancelar una fusión que se encuentra en proceso, por ejemplo, cuando se presenta un conflicto que todavía no se desea resolver.
Git intenta regresar al estado anterior al inicio de la fusión.

## 6. Git fetch

Es un comando que permite descargar commits, referencias y otra información del repositorio remoto sin integrar automáticamente los cambios en la rama local.

Es útil para revisar las modificaciones realizadas por otros colaboradores antes de incorporarlas.

## 7. Git pull

El comando `git pull` permite descargar e integrar los cambios del repositorio remoto en la rama local.

## 8. Git pull --no-rebase

Este comando permite descargar e integrar los cambios remotos utilizando una fusión o merge, en lugar de utilizar rebase.

Si existen modificaciones incompatibles entre la rama local y la remota, puede producirse un conflicto que deberá resolverse manualmente.

## 9. Rebase

Rebase es una herramienta de Git que permite reaplicar los commits de una rama sobre otra base.

Su finalidad es reorganizar el historial de cambios para obtener una estructura más lineal.

A diferencia de merge, rebase puede modificar los identificadores de los commits que reaplica, por lo que debe utilizarse con precaución cuando los cambios ya se han compartido.

## 10. Push rechazado (Rejected)

Un push rechazado puede ocurrir cuando el repositorio remoto contiene cambios que todavía no se encuentran integrados en el repositorio local.

Git rechaza el envío para evitar que se sobrescriba el historial de otros colaboradores.

Si se genera un conflicto, se debe resolver antes de realizar nuevamente el push.

## 11. Fork

Un Fork es una copia de un repositorio existente que se crea dentro de otra cuenta de GitHub.

Permite modificar un proyecto sin afectar directamente al repositorio original.

Es utilizado principalmente para colaborar en proyectos de código abierto.

## 12. Clone

Clone es una operación que permite descargar una copia de un repositorio remoto a una computadora.

La copia incluye los archivos y el historial del proyecto.

## 13. Origin

Origin es el nombre que Git asigna normalmente al repositorio remoto desde el cual se realiza una clonación.

Permite identificar el repositorio con el que se intercambian los cambios.

## 14. Upstream

Upstream es un nombre que se utiliza comúnmente para identificar el repositorio original del cual se creó un Fork.

Permite descargar las actualizaciones realizadas en el proyecto original.

## 15. Pull Request

Un Pull Request, también conocido como solicitud de extracción, es una herramienta de GitHub que permite proponer la incorporación de cambios de una rama o repositorio a otro.

Mediante esta herramienta, los colaboradores pueden revisar, comentar, aprobar o rechazar las modificaciones realizadas.

## 16. Tag

Un Tag o etiqueta es una referencia que permite identificar un commit importante dentro del historial de un proyecto.

Generalmente se utiliza para marcar versiones estables o entregas de un sistema.

## 17. Etiqueta anotada (Annotated Tag)

Una etiqueta anotada es un tipo de etiqueta que almacena información adicional, como el autor de la etiqueta, la fecha y un mensaje descriptivo.

## 18. Git log --oneline --graph

Este comando permite visualizar el historial de commits de manera resumida y mediante una representación gráfica de las ramas.

## 19. Git branch -a

Este comando permite consultar las ramas locales y las ramas de seguimiento remoto conocidas por Git.
