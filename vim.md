- `h` para moverse a la izquierda.
- `j` para moverse hacia abajo.
- `k` para moverse hacia arriba.
- `l` para moverse hacia la derecha.
- `gg` para moverse a la primer línea del archivo.
- `G` para moverse a la última línea del archivo.
- `Ctrl+w+h` o `Ctrl+h` para cambiar al panel izquierdo.
- `Ctrl+w+j` o `Ctrl+j` para cambiar al panel de abajo.
- `Ctrl+w+k` o `Ctrl+k` para cambiar al panel de arriba.
- `Ctrl+w+l` o `Ctrl+l` para cambiar al panel derecho.
- `Ctrl+e` para bajar linea por linea sin mover el cursor de posición.
- `Ctrl+d` para bajar media pantalla.
- `Ctrl+y` para subir linea por linea sin mover el cursor de posición.
- `Ctrl+u` para subir media pantalla.
- `Shift+$` para mover el cursor al final de la linea.
- `Shift+^` para mover el cursor al inicio de la linea.
- `v` para activar el modo ***Visual***.
- `Ctrl+o` en modo ***insertar*** para pasar puntualmente al modo ***visual***.
- `Ctrl+v` para activar el modo ***Bloque Visual***.
- `i` para activar el modo ***Insertar***.
- `a` para avanzar un caracter e insertar.
- `Shift+a` para insertar al final de la linea.
- `o` para insertar debajo de la linea.
- `O` para insertar arriba de la linea.
- `Shift+i`, en modo ***Bloque Visual*** inserta en todas las lineas seleccionadas.
- `dd` para cortar la linea o el texto seleccionado.
- `#dd` para cortar # lineas desde el cursor hacia abajo.
- `diw` cortar la palabra actual.
- `yy` para copiar la linea o el texto seleccionado.
- `#yy` para copiar # lineas desde el cursor hacia abajo.
- `yiw` para copiar la palabra actual.
- `u` para deshacer los cambios.
- `:w` para guardar los cambios.
- `:q` para cerrar el editor.
- `:q!` para cerrar el editor sin guardar los cambios.
- `:e` para actualizar el archivo.
- `/` para buscar coincidencias en el archivo de arriba a abajo.
- `?` para buscar coincidencias en el archivo de abajo a arriba.
- `*` al estar situado en una palabra para buscar sus coincidencias.
- `n` al buscar regex's para moverse a la siguiente.
- `N` al buscar regex's para moverse a la anterior.
- `f<c>` o `t<c>` para moverse al siguiente caracter `<c>` en la linea actual.
- `F<c>` o `T<c>` para moverse al caracter anterior `<c>` en la linea actual.
- `Ctrl+w+s`, `:split` o `:sp` para dividir horizontalmente la pantalla.
- `Ctrl+w+v`, `:vsplit` o `:vsp` para dividir verticalmente la pantalla.
- `:tabe` para abrir una nueva pestaña con un archivo o un buffer vacío.
- `gt` o `:tabn` para moverse a la pestaña siguiente.
- `gT` o `:tabp` para moverse a la pestaña anterior.
- `<n>gt` para cambiar a la pestaña `<n>`.
- `:tabfirst` para moverse a la primer pestaña.
- `:tablast` para moverse a la última pestaña.
- `:tabm <n>` para mover la pestaña a la posición `<n>`.
- `:tabnew <filename>` para cargar un archivo en una nueva pestaña.
- `vim -p <file1> <file2> <file3>` desde shell para iniciar una sesión vim en distintas pestañas.
- `:tabf <filename>` para encontrar un archivo en la ruta actual y abrirlo en una nueva pestaña.
- `:set ff=dos` para dar el formato _**dos**_ al archivo actual
- `:set ff=unix` para dar el formato _**unix**_ al archivo actual
- `:set noexpandtab` para insertar tabulaciones en lugar de espacios
- `:%retab!` para cambiar espacios por tabulaciones


# foldmethod

Con `foldmethod=manual`

- `zfj` para plegar dos lineas en una sola.
- `zo` para abrir el plegado.
- `zc` para cerrar el plegado.
- `za` para alternar el estado del plegado.
- `zfip` para plegar el parrafo en el que se encuentra el cursor.
- `zfG` para plegar de la posicion actual al final del archivo.
- `zfa{` para plegar los textos entre llaves `{}`.
- En el modo visual, se selecciona el texto que se quiere plegar y se usa `zf`.
- `:,+1fold` tambien sirve para plegar dos lineas en una, `+1` es el rango de plegado.
- `:n1,n2fold` para plegar de la linea `n1` a la linea `n2`.
- `zR` para abrir todos los plegados.
- `zM` para cerrar todos los plegados.
- `:h fold-commands` para ver la ayuda.

# substitute

Sintaxis para reemplazar en _**vim**_:

```
:rango s/patron/reemplazo/[cgil]
```

El rango puede ser:

- `<n>` numero de linea en donde se reemplazara.
- `<n1>,<n2>` rango de lineas a reemplazar.
- `.` para reemplazar en la linea actual.
- `$` para reemplazar en la ultima linea del archivo.
- `%` para reemplazar en todo el archivo.

Las opciones `[cgil]` se refieren a:

- `c` te obliga a confirmar en cada una de las sustituciones.
- `g` reemplaza todas las ocurrencias de la línea. Si no se añade esta opción solo cambiará la primera de las apariciones en la línea.
- `i` no distingue entre mayúsculas y minúsculas.
- `l` diferencia entre mayúsculas y minúsculas.

Asi, la sintaxis mas comun es:

```
:%s/patron/reemplazo/g
```

Ejemplos de sustituciones:

- `:%s/print\s*.*$/print(\1)` le pone paréntesis a todos los print
- `:%s/^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$//g` elimina colores en hexadecimal
- `:%s/^(?:[0-9a-f]{2}[\-:]?){6}(?<![\-:])$//g` elimina las direcciones MAC
- `:%s/<!\[CDATA\[(.*)\]\]>//g` eliminar etiquetas `CDATA`

# NeoVim

- `Ctrl+\ + Ctrl+n` para salir del modo _**terminal**_


## CodeCompanion

- `#{buffer:filename}` para agregar el contenido del archivo `filename` al contexto de la _**IA**_
- `/buffer` para usar la opcion de buffers de _**CodeCompanion**_

## TreeSitter

- `==` para formatear la línea actual aplicando la sintaxis de Tree-sitter
- `gg=G` para formatear el archivo completo desde la primera línea (gg) hasta la última (G)
- `=` en Modo Visual, para formatear únicamente el fragmento de código seleccionado