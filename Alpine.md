# Gestión de paquetes en Alpine

- `apk update` para actualizar los repositorios.
- `apk upgrade` para actualizar los paquetes del sistema.
- `apk add <package>` para instalar un paquete en el sistema.
- `apk del <package>` para eliminar un paquete del sistema.
- `apk list` para listar los paquetes instalados.


# Gestión de servicios en Alpine

- `rc-status -a` para ver el estado de los servicios.
- `rc-service <service> start` para iniciar un servicio.
- `rc-service <service> restart` para reiniciar un servicio.
- `rc-service <service> stop` para detener un servicio.
- `rc-update add <service> default` para habilitar un servicio a iniciar en el arranque del sistema.
- `rc-update del <service> default` para deshabilitar el inicio al arrancar.


# ssh

Instalar con

```ash
apk add openssh
```

Habilitar para arrancar al inicio con

```ash
rc-update add sshd default
```

Iniciar el servicio con

```ash
rc-service sshd start
```


# ftp

Instalar con

```ash
apk add vsftpd
```

Agregar

```conf
write_enable=YES
seccomp_sandbox=NO
```

Al archivo `/etc/vsftpd/vsftpd.conf` y habilitar e iniciar con

```ash
rc-update add vsftpd default
rc-service vsftpd start
```


# samba

Al terminar la configuración en [[samba#Configurando un servidor SMB en Debian|Configurando un servidor SMB en Debian]] se ejecuta

```ash
rc-update add samba default
rc-service samba start
```


# nfs

Al terminar la configuración basada en [[nfs#Configurando un servidor NFS|Configurando un servidor NFS]] se ejecuta

```ash
rc-update add rpcbind default
rc-update add nfs default
rc-service rpcbind start
rc-service nfs start
```

# Ollama

1. Ejecutar `apk add ollama` para instalar ollama en el sistema.
2. Ejecutar `addgroup -S ollama` para crear un grupo dedicado para ollama.
3. Ejecutar `adduser -S -G ollama -H -s /bin/ash ollama` para crear un usuario dedicado para ollama.
4. Crear el archivo `ollama` en `/etc/init.d/ollama` y agregar el siguiente contenido
```bash
#!/sbin/openrc-run
  
export OLLAMA_HOST=0.0.0.0:11434
  
name="ollama"
description="Ollama LLM Server"
command="/usr/bin/ollama"
command_args="serve"
command_background="true"
pidfile="/run/${RC_SVCNAME}.pid"

depend() {
   need net
}
```

3. Ejecutar `chmod 755 /etc/init.d/ollama` para permitir la ejecución del archivo.
4. Ejecutar `rc-update add ollama default` para ejecutar el servicio de ollama al arrancar el sistema.
5. Ejecutar `rc-service ollama start` para arrancar el servicio.
6. (Opcional) Ejecutar `rc-service ollama status` para ver el estado del servicio de ollama.

Ejecutar `rc-service ollama restart` para reiniciar el servicio si se hacen cambios o hay un problema con el servicio.