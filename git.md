- `git config --global user.name <username>` configura el nombre de usuario.
- `git config --global user.email <email>` configura el email de usuario.
- `git config --global core.editor <editor>` configura el editor por defecto.
- `git config --global alias.<alias> '<command>'` configura los alias usados por git.
- `git config --global init.defaultBranch <name>` configura el nombre por defecto de la rama.
- `git config --global --edit` para editar el archivo de configuración de git.
- `git config --list --show-origin` muestra información de la configuracion, si se encuentra en un repositorio, muestra informacion del repo.
- `git init` para iniciar un repositorio local.
- `git status` muestra el estado del repositorio.
- `git status -s` muestra una versión corta del estado del repo.
- `git status -bs` muestra la rama y el seguimiento de esta.
- `git show` para mostrar varios tipos de objetos.
- `git show --name-only <|hash>` para mostrar solo los nombres de archivos modificados e información del commit.
- `git show --name-status <|hash>` para mostrar los nombres de archivos modificados y su estado, además de la información del commit.
- `git show --stat` para ver el estado del commit y las lineas agregadas, modificadas y eliminadas de los archivos.
- `git add <filename>` agrega al repo el archivo `<filename>` para agregarlo a un commit.
- `git commit` para hacer un nuevo commit.
- `git commit -m "<commit>"` se hace un nuevo commit sin abrir el editor por defecto.
- `git commit -a -m "<commit>"` para agregar todos los cambios y crea el nuevo commit.
- `git commit --amend` agrega los cambios al último commit creado, esto sin crear uno nuevo, esto sirve para agregar cambios pequeños sin necesidad de agregarlos a un nuevo commit.
- `git commit --amend --no-edit` para enmendar cambios sin abrir el editor.
- `git branch` muestra todas las ramas del repo.
- `git branch -a` muestra todas las ramas del repo, incluyendo las remotas.
- `git branch <branchname>` crea una nueva rama.
- `git branch -d <branchname>` elimina una rama.
- `git branch -D <branchname>` fuerza la eliminación de una rama.
- `git branch -m <branchname>` cambia el nombre de la rama actual a `<branchname>`.
- `git branch -M <branchname>` fuerza el cambio del nombre de la rama actual a `<branchname>`.
- `git branch -v` muestra el nombre de rama, su hash y su commit.
- `git checkout <commithash/branchname>` para moverse a un commit o rama.
- `git checkout -b <branchname>` crea la rama `<branchname>` y se mueve a esta.
- `git checkout <commithash/branchname> -- path` para copiar archivos desde un commit o rama a otra.
- `git log` muestra los commits realizados a detalle.
- `git log -p` muestra los commits realizados y los cambios en el código.
- `git log --oneline` muestra los commits en una sola línea.
- `git log --oneline --graph` muestra los commits de forma gráfica.
- `git log --follow <filename>` hace el seguimiento de un archivo a través de los cambios del repo.
- `git log --follow -- <filename>` hace el seguimiento de un archivo aunque este fuera del área de trabajo o eliminado.
- `git diff <commithash> -- <path>` devuelve la diferencia que hay entre el `<path>` en un commit.
- `git diff <commithash1> <commithash2>` para ver la diferencia entre los dos commits.
- `git diff --name-only <hash1> <hash2>` para ver los archivos con cambios entre los dos commits.
- `git diff <commithash1>..<commithash2> -- <path>` devuelve la diferencia que hay con el `<path>` entre el `<commit1>` y el `<commit2>`.
- `git diff HEAD~# -- <path>` devuelve la diferencia que hay en el `<path>` entre el commit que se encuentra # commits detrás de `HEAD` y el commit actual.
- `git diff-tree --no-commit-id --name-only -r <HEAD|hash>` para mostrar los archivos con cambios entre los commits.
- `git diff --staged` para ver el `diff` de git en archivos que ya se encuentra en `stage`
- `git merge <branchname>` mezcla la rama `<branchname>` con la rama actual.
- `git cherry-pick <branch/commitHash>` para pasar toda la info de un commit a otra rama.
- `git revert <commithash>` corrige un error en algún commit y corrige los cambios en el código.
- `git reset [--hard|--soft] <commithash>` regresa el repo al commit deseado.
- `git clone <url>` clona un repositorio remoto.
- `git clone <url> --branch <branchname> --single-branch` clona unicamente la rama deseada con el nombre `<branchname>`.
- `git clone -b <branchname> --depth 1 <repo_url>` para clonar una sola rama sin historial profundo.
- `git pull` actualiza el repositorio local si es que el remoto fue modificado.
- `git remote remove origin` elimina la _url_ a la que apunta _origin_.
- `git push origin <branchname>` sube al repositorio remoto la rama `<branchname>` o actualiza los cambios en este.
- `git push -f origin <branchname>` fuerza los cambios en el repositorio remoto.
- `git reflog` para ver un historial de lo que se ha hecho en el repositorio.
- `git worktree add <path> <branch>` para crear un nuevo arbol de trabajo.
- `git worktree list` para listar los arboles de trabajo actuales.
- `git worktree prune` para eliminar los arboles de trabajo que ya no son necesarios o que ya no existen.
- `git worktree remove <path>` para eliminar un arbol de trabajo.
- `git archive --format tar --output <file_name>.tar <branch_name>` para crear un archivador de una rama.
- `git stash` (investigar sobre el comando).


# Subiendo un repositorio local

1. `git init`
2. `git add <list_of_files>`
3. `git commit -m "<first commit>"`
4. `git branch -M main`
5. `git remote add origin <url>`
6. `git push -u origin main`


# Sugerencias para crear commits

`<commit_type>[scope]: <description>`


## `<commit_type>`

- `feat`: Una nueva caracteristica para el usuario
- `fix`: Arreglo un bug que afecta al usuario
- `perf`: Cambios que mejoran el rendimiento del sitio
- `build`: Cambios en el sistema de build, tareas de despliegue o instalación
- `ci`: Cambios en la integración continua
- `docs`: Cambios en la documentación
- `refactor`: Refactorización del código como cambios de nombre de variables o funciones.
- `style`: Cambios de formato, tabulaciones, espacios o puntos y coma, etc; no afectan al usuario
- `test`: Añade tests o refactoriza uno existente


## `<scope>`

En monorepositorios multipaquete, se puede añadir tambíen la información del paquete que es afectado por el commit. Se le conoce como 'scope':

- `feat(backend)`: Descripción del commit.
- `fix(web)`: Descripción del commit.

# Creando un repositorio remoto en un servidor local

1. `useradd -m -d /home/git -s /usr/bin/git-shell git`
2. `sudo passwd git`
3. `sudo chown git:git -R /home/git`
4. `sudo chmod 700 -R /home/git`

Si se quiere tener una terminal no interactiva se crea el archivo `git-shell-commands/no-interactive-login` y se puede agregar el mensaje o acciones deseadas, como

```
#!/bin/sh
printf '%s\n' "Hi $USER! You've successfully authenticated, but I do not"
printf '%s\n' "provide interactive shell access."
exit 128
```

Si por el contrario se quiere una terminal interactiva y agregar comandos, se agregan scripts al directorio `git-shell-commands/`, como el archivo `newRepo`


## Creando un nuevo repositorio

1. `mkdir <git_dir>`
2. `cd <git_dir>`
3. `git init --bare`
4. `echo "ref: refs/heads/main" > HEAD`


# [git lfs](https://git-lfs.com/)

An open source Git extension for versioning large files

Git Large File Storage (LFS) replaces large files such as audio samples, videos, datasets, and graphics with text pointers inside Git, while storing the file contents on a remote server like GitHub.com or GitHub Enterprise.


# Versioning (SemVer)

Hoy en día, el estándar de la industria que casi todo el mundo usa se llama **Versionado Semántico** (o _Semantic Versioning_, abreviado como **SemVer**). Vamos a destriparlo de forma muy fácil.

---
## La regla de los tres números: X.Y.Z

Una versión semántica se compone siempre de tres números separados por puntos: **Mayor.Menor.Parche** (en inglés: _Major.Minor.Patch_). Por ejemplo: 1.4.2.

Cada número cambia según el **impacto** de lo que hayas modificado en tu código:

| Número          | Nombre               | ¿Cuándo se cambia?                                                                                                                                                                               | Ejemplo                                                                                                       |
| --------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| **X** (Primero) | **Mayor** (_Major_)  | Cuando haces cambios tan grandes que **rompen la compatibilidad** con la versión anterior. Si el usuario actualiza, algo de su configuración vieja dejará de funcionar o cambiará drásticamente. | Reescribiste la app desde cero, cambiaste la base de datos por completo o quitaste una función principal.     |
| **Y** (Segundo) | **Menor** (_Minor_)  | Cuando añades **nuevas funciones**, pero todo lo que ya existía sigue funcionando perfectamente (es retrocompatible).                                                                            | Añadiste un "Modo Oscuro", un nuevo botón de reportes o una sección de perfil que antes no estaba.            |
| **Z** (Tercero) | **Parche** (_Patch_) | Cuando solo estás **arreglando errores** (_bugs_) o haciendo optimizaciones internas. No hay funciones nuevas, solo correcciones.                                                                | Corregiste un error donde la app se cerraba sola al presionar un botón, o arreglaste una falta de ortografía. |

---

## ¿Cómo van cambiando los números? (Reglas de reinicio)

Esto es lo que a veces confunde al principio, pero la regla es muy lógica: **cuando aumentas un número a la izquierda, los de la derecha se reinician a cero.**

Imagina que estás lanzando tu app por primera vez:

1. **1.0.0** -> Tu primer lanzamiento oficial y estable.
2. **1.0.1** -> Encontraste un error visual en el menú y lo arreglaste (cambia el _Parche_).
3. **1.1.0** -> Decides añadir una función de chat. Como es algo nuevo y no rompe nada, aumentas la versión _Menor_ y el parche vuelve a 0.
4. **1.1.1** -> El chat tenía un fallo y lo reparas (cambia el _Parche_).
5. **2.0.0** -> Decides cambiar el diseño de la app por completo y la forma en que los usuarios inician sesión (los métodos antiguos ya no funcionan). Esto es un cambio _Mayor_, así que aumentas el primer número y los otros dos vuelven a 0.

> 💡 **Nota importante:** Los números no se limitan al 9. Puedes tener perfectamente la versión 1.12.4 o 2.0.15. ¡No se pasa al siguiente nivel solo por llegar al 9!

---

## ¿Y qué pasa antes del lanzamiento? (La etapa 0.X.Y)

Mientras estás desarrollando la aplicación en tu computadora y aún no la lanzas al público general, se suele usar la versión **0.1.0**.

El cero al principio significa: _"Esta app está en desarrollo inicial, todo puede cambiar y romperse en cualquier momento"_. Así no te presionas con las reglas estrictas de compatibilidad hasta que decidas que está lista para su versión 1.0.0.

## Conectando el versionado semántico con git

Vamos a estructurarlo en tres partes: cómo usar Git para marcar las versiones, cómo estructurar tu CHANGELOG y el flujo de trabajo diario.

---

### 1. Git: El uso de las Etiquetas (_Tags_)

En Git, para guardar una foto exacta de tu código en el momento del lanzamiento, usamos los **Tags**. Un tag es simplemente un marcador permanente adjunto a un commit específico.

Cuando decides que tu código está listo para una nueva versión (por ejemplo, la 1.0.0), ejecutas los siguientes comandos en tu terminal:

1. **Asegura y confirma tus cambios:** Paso previo. Asegúrate de que todo tu código esté guardado y subido a tu rama principal (generalmente main o master).

```shell
git add .
git commit -m "feat: implementar pantalla de inicio de sesión"
```

2. **Crea la etiqueta de versión:** Local. Crea una etiqueta anotada (lleva el mensaje de lo que incluye). La -a indica que es anotada y la -m es el mensaje explicativo.

```shell
git tag -a v1.0.0 -m "Lanzamiento oficial de la versión 1.0.0"
```
Para agregar un tag a un commit ya existente ejecutar
```bash
git tag -a vx.y.z <commit_hash> -m "Message"
```

3. **Sube tus cambios al servidor remoto:** Push estándar. Sube tu código a GitHub, GitLab o tu servidor local como lo haces normalmente.

```shell
git push origin main
```

4. **Sube la etiqueta al servidor:** Push de Tags. Por defecto, git push no sube las etiquetas. Tienes que enviarlas explícitamente para que aparezcan en tu servidor de Git.

```shell
git push origin v1.0.0
```

> 💡 **Tip:** Si estás usando plataformas como GitHub o GitLab, al subir este tag se creará automáticamente una sección llamada **"Releases"**, donde los usuarios podrán descargar el código fuente exacto de esa versión.

---

### 2. El archivo CHANGELOG.md

Un CHANGELOG es un archivo de texto (en formato Markdown .md) que vive en la raíz de tu proyecto. Su único objetivo es listar de forma ordenada y humana los cambios de cada versión.

El estándar más recomendado se llama **Keep a CHANGELOG**. En lugar de escribir "arreglé cosas", organiza los cambios bajo subtítulos específicos. Aquí tienes una plantilla real de cómo se vería tu archivo:

```md
# Historial de Cambios (CHANGELOG)

Todos los cambios notables en este proyecto serán documentados en este archivo.
El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/)
y este proyecto se adhiere a [Versionado Semántico](https://semver.org/lang/es/).

## [1.1.0] - 2026-05-21
### Añadido (Added)
- Nueva pantalla de perfil de usuario con opción de subir avatar.
- Soporte para idioma inglés en toda la interfaz.

### Cambiado (Changed)
- Se optimizó el tamaño de las imágenes del menú principal para acelerar la carga.

## [1.0.1] - 2026-05-10
### Arreglado (Fixed)
- Corregido un fallo donde la app se cerraba inesperadamente al presionar el botón "Salir".
- Reparado el error ortográfico en la pantalla de bienvenida.

## [1.0.0] - 2026-05-01
- Lanzamiento inicial de la aplicación con funciones básicas de registro y navegación.

```

### Las categorías estándar que debes usar:

- **Añadido**: Para funciones totalmente nuevas.
- **Cambiado**: Para modificaciones en funciones que ya existían.
- **Arreglado**: Para cualquier corrección de fallos (_bugfixes_).
- **Eliminado**: Para funciones viejas que decidiste quitar de la app.

---

### 3. El Flujo de Trabajo Diario

Para que no se vuelva un caos, este es el orden ideal que deberías seguir cada vez que completes un ciclo de desarrollo:

1. **Escribe código:** Desarrolla tus funciones o arregla tus _bugs_.
2. **Actualiza el CHANGELOG:** Justo antes de cerrar la versión, abre tu archivo CHANGELOG.md, añade la nueva versión arriba del todo con la fecha de hoy y escribe qué hiciste.
3. **Haz el Commit:** Guarda todo en Git (incluyendo el archivo CHANGELOG modificado).
4. **Pon la etiqueta:** Ejecuta tu git tag -a vX.Y.Z.
5. **Sube todo:** Haz git push y luego git push origin --tags (este último sube todos los tags pendientes a la vez).