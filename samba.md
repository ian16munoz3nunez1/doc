# Configurando un servidor SMB en Debian

Para iniciar un servidor `SMB` y conectarse a uno se instalan los siguientes paquetes:

```bash
# Debian
sudo apt update
sudo apt install samba samba-common-bin smbclient cifs-utils
```

```bash
# Alpine
apk update
apk add samba
```

Un ejemplo para crear un directorio es el siguiente

```
mkdir /home/<username>/shared/
sudo chmod -R (777)/(740) /home/<username>/shared/
```

Se pude crear un nuevo usuario con `useradd <username>` y usar los siguientes comandos

```
mkdir /home/<username>/shared/
sudo chown -R nobody:nogroup /home/<username>/shared/
sudo chmod -R (777)/(740) /home/<username>/shared/
sudo chgrp -R sambashare /home/<username>/shared/
```

Luego de configurar el directorio para el servidor `Samba` se crea una contraseña para el usuario con `sudo smbpasswd -a <username>`.

Despues de configurar el servidor, se agrega lo siguiente

```
[share]
comment = Samba Server
path = /home/<username>/shared
read only = no
public = yes
writable = yes
browsable = yes
```

al archivo `/etc/samba/smb.conf`

# Montando el servidor SMB en `Linux`

Para revisar los puntos de montaje desde un cliente de `Linux` se usa el comando:

```
smbclient -L <hostname/IPaddress> -U <username>
```

Para conectarse al servidor se puede usar el comando:

```
sudo mount.cifs //<hostname or IP address>/<share> /mount/target/ -o user=<name>
```

o

```
sudo mount -t cifs //<hostname or IP address>/<share> /mount/target/ -o user=<name>
```


# Montando el servidor SMB en `Windows`

Para montar un sistema de archivos `SMB` en una unidad de `Windows` se selecciona la opción _**Conectar a una unidad de red...**_ en el explorador de archivos

![[src/smb1.png]]

En la ventana emergente se ingresa la letra de unidad, la dirección del servidor, el directorio a montar y se selecciona la opción _**Conectar con otras credenciales**_

![[smb2.png]]

En la última ventana se ingresan las credenciales del servidor

![[smb3.png]]

Otra forma de montar un sistema de archivos `SMB` es por medio de comandos con

```
net use x: \\<server_ip>\<path\to\shared\folder> /user:<username> <password>
```

Este comando se puede insertar en un script de batch y ejecutar el archivo para montar en la unidad de forma más sencilla.
