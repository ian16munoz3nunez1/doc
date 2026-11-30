# Configurando un servidor NFS

1. Instalar la libreria necesaria

```bash
# Debian
sudo apt-get install nfs-kernel-server
```

```bash
# Alpine
apk add nfs-utils
```

2. Crear un directorio para ser compartido en la red, por ejemplo:

```
mkdir -p /nfs/<user>
```

3. Permitir acceso y dar todos los permisos al directorio

```
chmod 777 -R /nfs
```

4. Montar el directorio que se quiere compartir en el nuevo directorio

```
sudo mount --bind /home/<user> /nfs/<user>
```

para no montar los directorios manualmente todo el tiempo, se puede agregar

```
/home/<user> /nfs/<user> none bind 0 0
```

al archivo `/etc/fstab`

5. Revisar que el archivo `/etc/idmapd.conf` tenga lo siguiente

```
[Mapping]

Nobody-User = nobody
Nobody-Group = nogroup
```

tambien revisar si el usuario `nobody` y el grupo `nogroup` se encuentran en `/etc/passwd` y `/etc/group` respectivamente

6. Agregar lo siguiente

```
/nfs        192.168.1.0/24(rw,fsid=0,insecure,no_subtree_check,async)
/nfs/<user> 192.168.1.0/24(rw,nohide,insecure,no_subtree_check,async)
```

al archivo `/etc/exports`

7. (Opcional) Para permitir el acceso solamente a algunos dispositivos, se agrega

```
rpcbind mountd nfsd statd lockd rquotad : ALL
```

al archivo `/etc/hosts.deny`

y se agrega

```
rpcbind mountd nfsd statd lockd rquotad : <list of IPv4s>
```

al archivo `/etc/hosts.allow`

8. Para finalizar, se reinicia el servicio NFS con

```
sudo systemctl restart nfs-kernel-server
```


# Configurando un cliente NFS

1. Instalar la libreria necesaria con

```
sudo apt-get install nfs-common
```

2. Montar el directorio con

```
sudo mount -t nfs -o proto=tcp,port=2049 <nfs-server-IP>:/ /mount/target
```

3. (Opcional) Para montar automaticamente el NFS se puede agregar

```
<nfs-server-IP>:/ /mnt nfs auto 0 0
```

al archivo `/etc/fstab`