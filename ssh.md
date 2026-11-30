- `systemctl enable ssh` para iniciar el servicio ssh desde el arranque.
- `ssh-keygen` para generar una clave ssh en `~/.ssh`.
- `ssh-keygen -t rsa` para generar una clave ssh rsa en `~/.ssh`.
- `ssh-copy-id <username>@<IP>` para copiar la clave ssh a un equipo.
- `ssh <username>@<IP> -p 8022` para conectarse con Termux.
- `ssh-keygen -f '/home/<username>/.ssh/known_hosts' -R '<IPaddress>'` para eliminar un host del archivo.
- `journalctl -u sshd` para ver logins fallidos o exitosos en servidor.
- `ss -ta | grep sshd` para ver las sesiones con informacion de red en servidor.
- `ps aux | grep sshd` para ver las sesiones con informacion de proceso en servidor.
- `sshfs <user>@<hostname|ip>:</path/to/remote_directory> <local directory>` para montar un directorio remoto en el equipo local con `ssh`.

Para configurar un host para ssh en el archivo `~/.ssh/config`

```
Host <nombre_de_host_alias>
  HostName <ip>
  User <username>
  Port <puerto>
```

Por ejemplo, para configurar un host para GitLab

```
Host gitlab
    HostName 10.1.0.64
    User git
    Port 2222
```


# Alpine
![[Alpine#ssh]]


# Windows
![[Windows#ssh]]