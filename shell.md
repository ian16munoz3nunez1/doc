# Gestión de paquetes


![[Debian#Gestión de paquetes en Debian]]


![[openSUSE#Gestión de paquetes en openSUSE]]


![[Alpine#Gestión de paquetes en Alpine]]


# Administración de sistema

- `free -h` para ver la RAM utilizada.
- `lscpu` para tener información del equipo.
- `lsmem` para tener información de la memoria.
- `cat /etc/shells` para ver las terminales disponibles.
- `dmesg -T -x` para listar los mensajes del buffer del kernel.
- `echo $SHELL`, `echo $0` o `echo $TERM` para ver el tipo de terminal.
- `echo <password> | sudo -S <comando>` para ejecutar un comando con permisos de administrador
- `echo <password> | sudo -u <user_name> -S <comando>` para ejecutar un comando como el usuario indicado.
- `echo <msg> > /dev/pts/<n>` para mostrar un mensaje en la terminal `<n>`.
- `init` para enviar comandos de control a init, modo de rescate, apagado, reinicio, etc.
- `lsb_release -a` muestra información del release del sistema.
- `sudo dmidecode` para tener información del sistema.
- `uname -a` para tener información del sistema.
- `uname -srm` muestra información del kernel.
- `uptime` para mostrar cuanto tiempo el sistema ha estado corriendo, entre otra información.
- `whereis <command>` o `which <command>` para mostrar la ubicación de un archivo ejecutable.
- `tty` para ver el numero de terminal actual.
- `xev` para ver el valor de las teclas en el teclado.


# Fecha y hora

- `cal` o `ncal` para ver un calendario o la fecha actual.
- `date` para ver la fecha y hora.
- `ln -sfn /usr/share/zoneinfo/America/Mexico_City /etc/localtime` para cambiar la zona horaria a la de México.
- `timedatectl` para ver la configuracion de fecha y hora y el servicio NTP.


# Gestión de usuarios

- `whoami` muestra el usuario actual y `who` muestra información del usuario.
- `getent passwd <username>` y `getent group <username>` muestran información del usuario.
- `users` muestra los usuarios del sistema.
- `groups` muestra los grupos del sistema.
- `useradd` para crear un nuevo usuario.
- `usermod` para modificar un usuario.
- `userdel` para eliminar un usuario.
- `groupadd` para crear un nuevo grupo.
- `groupmod` para modificar un grupo.
- `groupdel` para eliminar un grupo.
- `chown <user>:<group> <files>` para cambiar el propietario de un archivo.
- `chmod` para cambiar los permisos de un archivo o directorio.
- `chgrp` para cambiar el grupo propiertario de un archivo.
- `useradd -rm -d /home/<username> -s /bin/<shelltype> <username>` para crear un usuario con el `<shelltype>` y asignar el directorio `/home/<username>` al usuario. deseado y su estructura de directorios.
- `passwd <username>` para generar una contraseña para el usuario `<username>`.
- `usermod -aG sudoers <username>` para agregar un usuario al grupo de `sudoers`.
- `usermod -d <dirname> <username>` para asignar el directorio `<dirname>` al usuario `<username>`.
- `echo $USER` para ver el nombre de usuario.
- `groups <username>` para ver los grupos a los que pertenece el usuario `<username>`.
- `id` para mostrar el id y nombre de los grupos a los que pertenece el usuario.
- `id -Gn <username>` para ver los grupos a los que pertenece el usuario `<username>`.
- `w` para ver lo que hacen los usuarios.
- `whoami` para ver el nombre de usuario.
- `cut -d: -f1 /etc/passwd` para ver todos los usuarios.
- Para mostrar los usuarios en la lista de _**lightdm**_ o _**gdm3**_ se configuran los archivos del directorio: `/var/lib/AccountsService/users/<user_name>` y se agrega el siguiente contenido
```toml
[org.freedesktop.DisplayManager.AccountsService]
BackgroundFile='</path/to/background/file.png>'

[User]
Session=
XSession=lightdm-xsession
Icon=</path/to/face/file.png>
SystemAccount=false
```


# Comandos básicos

- `touch <filename>` para crear un archivo vacío.
- `mkdir <directory>` para crear un directorio vacío.
- `rmdir <directory>` borra un directorio si está vacío.
- `ls` para listar archivos de un directorio.
- `cat <filename>` para ver el contenido de un archivo.
- `watch -n 1 "<command>"` para ver la salida de un comando cada segundo.
- `telnet mapscii.me` para ver un mapa desde terminal.
- `cat <filename> | xclip -sel clipboard` para copiar el contenido de un archivo desde terminal.


# Lista de archivos y directorios

- `ls | wc -l` para contar el número de archivos en un directorio.
- `ls -d */` o `ls -F | grep /` para listar los directorios.
- `ls -l /dev/disk/by-uuid` o `ls -l /dev/disk/by-label` para listar los discos conectados.


# Enlaces

- `ln -s <origin_absolute_path> <destination_absolute_path>` para crear un enlace simbolico a un archivo.
- `readlink -f <file_name>` para mostrar el valor de un enlace simbolico.


# Archivadores

- `tar -cvf <filename>.tar <directory | files list>` para archivar una lista de archivos o un directorio en un archivo `.tar`.
- `tar -cvzf <filename>.tgz <directory | files list>` para archivar una lista de archivos o un directorio en un archivo `.tar` con `gzip`.
- `tar -xvf <filename>.tar` para descomprimir un archivo `.tar`.
- `tar -xvzf <filename>.tgz` para descomprimir un archivo `.tgz`.
- `tar -xvf <filename>.tar -C </path/to/directory>` para descomprimir en el directorio especificado.


## Encriptación de archivadores

- `tar -cvzpf - * | openssl enc -e -aes256 -out <filename>.tgz` para comprimir un archivo encriptado.
- `openssl enc -d -aes256 -in <filename>.tgz | tar -xvz -C <directory>` para descomprimir un archivo.


# Búsqueda de archivos

- `find . -maxdepth=1 -type f | wc -l` para contar el número de archivos en el directorio actual.
- `find -name '*.<ext>' -type f` para listar archivos con cierta extensión.
- `find -name '*.<ext>' -type f -delete` para eliminar archivos con cierta extensión.
- `find -type f -print0 | xargs -0 -I % md5sum % | tee <file>` para crear un archivo checksum con md5.
- `find . -type f -printf '%T@ %p\n' | sort -n | cut -d' ' -f2-
- `find src/ -maxdepth 1 -type f ! -name '*.txt' -exec {} dst/ \;` para copiar archivos exceptuando la extensión deseada.
- `find . -type f ! -name '*.txt' -exec cp --parents {} dst/ \;` para copiar archivos exceptuando la extensión deseada de forma recursiva respetando la estructura de subdirectorios.


# Ejecución de comandos y scripts automática con `crontab`

- `crontab -e` para programar y ejecutar tareas.
- `crontab -l` para listar las tareas que se ejecutan constantemente.


# Servicios

![[servicios#Gestión de servicios]]

![[servicios#Crear un servicio]]

![[Alpine#Gestión de servicios en Alpine]]

![[network#Servicios de red]]


# Dispositivos y drivers

- `egrep -i 'synap|alps|etps|elan' /proc/bus/input/devices` para buscar dispositivos relacionados al touchpad.
- `grep -i "Using input driver" /var/log/Xorg.0.log` para buscar los dispositivos de entrada que están siendo usados.
- `lshw` para listar el hardware y los archivos y carpetas de estos.
- `lsmod` muestra el estatus de los modulos del kernel.
- `lspci` muestra los dispositivos detectados y su información.
- `modinfo` muestra información de los módulos del kernel.
- `modprobe -a <module>` para agregar un módulo al kernel.
- `modprobe -r <module>` para remover un módulo del kernel.
- `sudo evtest /dev/input/event<x>` para testear los eventos de los dispositivos enlazados al evento `<x>`.
- `xinput --list` muestra los dispositivos de entrada detectados.
- `xinput --list-props <id>` muestra información del dispositivo de entrada con el id `<id>`.
- `xinput enable <device_id>` para habilitar un dispositivo.
- `xinput disable <device_id>` para deshabilitar un dispositivo.
- `xmodmap` para modificar y listar la configuración de mapeo de teclado y botones de touchpad.


# Metadatos de archivos

- `exiftool [-|h|v] <filename>` para ver los metadatos de un archivo.
- `exiftool -tag="<label>"` para agregar un tag o metadato al archivo.


# Discos e imágenes

- `dd if=/dev/zero of=<path/to/device> bs=1M count=1` para formatear un dispositivo.
- `dd if=<path/to/image> of=<path/to/device> bs=4M status=progress oflag=sync` para quemar una imagen sobre un dispositivo.
- `dd if=</path/to/device> bs=4M conv=sparse status=progress | gzip -9 > </path/to/image/file>` para capturar y comprimir en una imagen el sistema de un disco
- `gunzip -c </path/to/image> | dd of=</path/to/device> bs=4M status=progress` para restaurar la imagen en un disco
- Para crear una imagen de disco de `8G`
    1. `dd if=/dev/zero of=</path/to/image>.img bs=1G count=8`
    2. `mkfs.ext4 </path/to/image>.img` para formatear la imagen con formato `ext4`
    3. `mount -o loop </path/to/image>.img </path/to/mount/dir/>`
    4. Agregar `</path/to/image>.img </path/to/mount/dir> ext4 loop,defaults 0 0` a `/etc/fstab`
- Para aumentar la capacidad de una imagen de disco y su partición:
    1. `umount </path/to/mount/dir>` para desmontar la imagen de disco
    2. `dd if=/dev/zero bs=\d[KMG] count=\d+ >> </path/to/image>.img` para agregar bytes al archivo de imagen
    3. `e2fsck -f </path/to/image>`
    4. `sudo resize2fs </path/to/image>` para terminar de aumentar la capacidad
- `df -h` muestra particiones, su tamaño y el espacio usado y disponible.
- `lsblk` muestra los discos, sus particiones, tamaño y el tipo de sistema de archivos.
- `mount <device> <mountpoint>` para montar un disco conectado.
- `mount -o gid=<gid>,uid=<uid> <device> <mountpoint>` para montar un dispositivo con permisos para el grupo y usuario asignado.
- `sudo fdisk -l` para listar los discos disponibles.
- `sudo mkdosfs -F 32 -I /dev/sdx -n <unitName>` formatea la unidad indicada y le da el nombre `<unitName>`.
- `sudo mkfs.<type> -I /dev/sdx -n <unitName>` formatea la unidad indicada con el tipo de sistema de archivos `<type>` y le asigna el nombre `<unitName>`.
- `partclone.<fs_type> -c -s </path/to/partition> | gzip -9 > </path/to/image>.img.gz` para capturar una particion de un disco
- Comandos para restaurar una particion de una imagen a un disco:
    - `gunzip -c </path/to/image>.img.gz | partclone.<fs_type> -r -o </path/to/partition>`
    - `zcat </path/to/image>.img.gz | partclone.<fs_type> -r -o </path/to/partition>`
    - `gzip -c -d </path/to/image>.img.gz | partclone.<fs_type> -r -o </path/to/partition>`
- `umount <mountpoint>` para desmontar un disco.


## CDs/DVDs

- `sudo modprobe sg` Para habilitar el módulo de driver _**SCSI**_ (opcional)
- `sudo wodim --devices` para listar los dispositivos conectados
- `sudo wodim -checkdrive dev=/dev/sr0` para mostrar información del dispositivo conectado
- `sudo wodim dev=/dev/sr0 -v blank=fast` para limpiar/borrar el disco
- `genisoimage -o <filename>.iso -J -r <directory>/` para generar una imagen `.iso` para quemar/grabar en el CD/DVD
- `sudo wodim dev=/dev/sr0 -v speed=4 -dao <filename>.iso` para quemar/grabar la imagen `.iso` generada
- `mount -t iso9660 -o ro /dev/sr0 /mnt/cdrom` para montar la unidad en un directorio del sistema
- `sudo eject /dev/sr0` para expulsar el CD/DVD
- `dvd+rw-mediainfo /dev/sr0` para ver la información de un DVD
- `growisofs -dvd-compat -Z /dev/sr0=<filename>.iso` para quemar/grabar la imagen `.iso` en el DVD
- `sudo cd-info --cdrom-device=/dev/sr0` para ver la información de un disco
- `cdparanoia -d /dev/sr0 -B 1-13` para extraer los archivos de un disco, en este caso específico son 13 pistas de audio
- `cdrdao read-cd --device /dev/sr0 --datafile filename.bin filename.toc` para extraer la imagen de un disco de audio