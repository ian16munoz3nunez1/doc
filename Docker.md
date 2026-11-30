# Para instalar docker

- `sudo apt install -y docker.io`
- `sudo systemctl enable docker --now`
- `sudo usermod -aG docker $USER`


# Para instalar docker-ce

```
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" | \
sudo tee /etc/apt/sources.list.d/docker.list
```

```
curl -fsSL https://download.docker.com/linux/debian/gpg |
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

- `sudo apt update` para actualizar los repos.
- `sudo apt install -y docker-ce docker-ce-cli containerd.io` para instalar docker-ce.


# Comandos

- `docker pull debian` para instalar Debian.
- `docker pull ubuntu` para instalar Ubuntu.
- `docker pull opensuse/leap` para instalar openSUSE Leap.
- `docker pull jenkins/jenkins` para instalar Jenkins.
- `docker build . -t <image_tag>` para generar una imagen con un archivo _**dockerfile**_.
- `docker images` para listar las imagenes instalads.
- `docker run <image_tag>` para arrancar una imagen.
- `docker run -d <image_tag>` para arrancar una imagen en segundo plano.
- `docker ps` para ver los procesos corriendo.
- `docker ps -a` para ver todos los procesos.
- `docker start <process_hash>` para iniciar un proceso.
- `docker attach <process_hash>` para usar un proceso.
- `docker exec -it <process_hash> /bin/bash` para abrir una terminal en un proceso.
- `Ctrl+P+Q` dentro de un proceso para salir.
- `docker stop <process_hash>` para detener un proceso.
- `docker rm <process_hash>` para eliminar un proceso.
- `docker rmi <image_hash/image_name>` para eliminar una imagen.
- `docker network create my_net --subnet 10.1.0.0/24` para crear una red de usuario.
- `docker save -o <filename>.tar <image_name>:<tag>` para exportar una imagen Docker
- `docker load -i <filename>.tar` para importar una imagen Docker


# Imagenes

- [Debian](https://hub.docker.com/_/debian)
- [Ubuntu](https://hub.docker.com/_/ubuntu)
- [Kali](https://hub.docker.com/r/kalilinux/kali-rolling)
- [openSUSE](https://hub.docker.com/r/opensuse/leap)
- [Alpine](https://hub.docker.com/_/alpine)
- [Docker-osX](https://github.com/sickcodes/Docker-OSX)
- [Oracle Linux](https://hub.docker.com/_/oraclelinux)
- [Amazon Linux](https://hub.docker.com/_/amazonlinux)
- [Jenkins](https://hub.docker.com/r/jenkins/jenkins)
- [GitLab](https://hub.docker.com/r/gitlab/gitlab-ce)
- [Nextcloud](https://hub.docker.com/_/nextcloud)
- [Gazebo](https://hub.docker.com/_/gazebo)
- [ROS](https://hub.docker.com/_/ros)
- [Dart](https://hub.docker.com/_/dart)
- [Swift](https://hub.docker.com/_/swift)
- [MSSQL](https://hub.docker.com/r/microsoft/mssql-server)
- [.NET](https://hub.docker.com/r/microsoft/dotnet)
- [Windows](https://hub.docker.com/r/microsoft/windows)
- [Windows Server](https://hub.docker.com/r/microsoft/windows-server)


# Para instalar docker compose

```
sudo apt install docker-compose-plugin
```


# myserver

1. Crear el archivo `Dockerfile` en `home`
2. Ejecutar `docker build . -t myserver`/`docker build . --network host -t myserver`
3. Ejecutar `docker build . --no-cache -t myserver` para generar una imagen desde cero
4. Crear una red de usuario con `docker network create my_net --subnet 10.1.0.0/24`
5. Ejecutar la nueva imagen con `docker run --net my_net --ip 10.1.0.4 -d myserver`
6. Para asignar un nombre a la imagen ejecutar `docker run --name myserver --net my_net --ip 10.1.0.4 -d myserver`
7. Para entrar a la imagen creada ejecutar `docker exec -it <dock_hash> /bin/bash`


# kali

1. Utilizar un archivo `Dockerfile` en `home`
2. Construir la imagen con

```
docker build . -t kali -f Dockerfile --no-cache --network host
```

3. Para ejecutar la nueva imagen `kali` se puede simplemente ejecutar

```
docker run --name kali --privileged --net host -dit kali
```

Si se quieren usar GUIs con `python` o `java` se ejecuta

```
docker run --name kali --privileged --net host -it \
-e DISPLAY=$DISPLAY \
-v /tmp/.X11-unix:/tmp/.X11-unix:ro \
-v /etc/localtime:/etc/localtime:ro \
-d kali
```

Si se quieren usar programs como `ristretto` o `mpv` se ejecuta lo siguiente

```
docker run --name kali --privileged --net host -it
-e DISPLAY
-v /tmp/.X11-unix:/tmp/.X11-unix:ro
-v /etc/localtime:/etc/localtime:ro
--device /dev/dri
--device /dev/snd
-e PULSE_SERVER=unix:/run/user/1000/pulse/native
-v /run/user/1000/pulse:/run/user/1000/pulse
-d kali
```

agregado a esto, se necesitan ejecutar estos dos comandos extra:

```
xhost +local:docker
xhost +local:root
```

4. Para agregar el docker a la red del host se utiliza

```
docker network connect host kali
```

si se quiere agregar a otra red, solo se cambia `host` por el nombre de la red deseada


# GitLab

![[GitLab]]


# Jenkins

![[Jenkins#Setup]]


# nginx

![[nginx]]

