- `tmux ls` para listar las sesiones.
- `tmux a -t <session>` para entrar en la sesión `<session>`.
- `tmux new` para crear una sesión con nombre predeterminado.
- `tmux new -s <session>` para crear una nueva sesión con el nombre `<session>`.
- `tmux kill-session -t <session>` para matar una sesión de tmux.
- `tmux kill-session -aC` para matar todas las sesions de tmux.
- `tmux kill-server` para matar el servicio de `tmux` y todas las sesiones.
- `tmux rename-session -t <old_session_name> <new_session_name>` para renombrar la sesión.

Dentro de una sesión usando el prefijo `Ctrl+b`:

- `"` para dividir el panel en 2, arriba y abajo.
- `$` para renombrar la sesión actual.
- `%` para dividir el panel en 2, izquierda y derecha.
- `q` para listar brevemente el indice de los paneles.
- `x` para matar el panel actual.
- `c` para crear una nueva ventana.
- `,` para renombrar la ventana actual.
- `n` para cambiar a la ventana siguiente.
- `p` para cambiar a la ventana anterior.
- `w` para seleccionar una ventana interactivamente.
- `.` para cambiar el indice de la ventana actual.
- `0 to 9` seleccionar una ventana del 0 al 9.
- `&` para matar la ventana actual.
- `(` para cambiar a la sesión previa.
- `)` para cambiar a la sesión siguiente.
- `?` para listar todos los atajos de teclas.
- `D` para elegir un cliente a desplegar.
- `d` para desplegar el cliente actual (salir de la sesión).
- `i` para mostrar información de la ventana actual.
- `s` para seleccionar una nueva sesión del cliente actual de forma interactiva.
- `t` para mostrar la hora.
- `[` para entrar en modo de copiado o moverse por la terminal.

## Archivo de configuración

Agregar la siguiente configuración al archivo `~/.tmux.conf` para configurar el comportamiento de tmux

```
# set -g mouse on
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R
```