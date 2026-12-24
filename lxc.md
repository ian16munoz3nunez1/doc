Para listar las imagenes `lxc` actuales

```
lxc-ls -f
```

Para crear una imagen de `ubuntu`

```
sudo lxc-create -n kali -t download -- -d ubuntu -r jammy -a amd64
```

Para eliminar una imagen existente

```
sudo lxc-destory -n ubuntu
```

Para iniciar una imagen

```
sudo lxc-start -n ubuntu
```

Para conectarse a una imagen en ejecución

```
sudo lxc-attach -n ubuntu
```

Para detener una imagen en ejecución

```
sudo lxc-stop -n ubuntu
```

Para ejecutar un comando dentro del contenedor

```
sudo lxc-attach -n ubuntu -- ls
```

Para compartir la red del host con un contenedor

```
sudo lxc-start -n <container_name> --share-net 1
```