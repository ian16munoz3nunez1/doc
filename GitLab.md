Para instalar el contenedor de _**GitLab Community Edition**_

```
docker pull gitlab/gitlab-ce
```

Para listar las imagenes instaladas

```
docker images
```

Para ejecutar la imagen de GitLab

```
docker run -p 8000:80 \
-p 443:443 \
-p 2222:22 \
-v ./.gitlab/config:/etc/gitlab \
-v ./.gitlab/data:/var/opt/gitlab \
-d gitlab/gitlab-ce
```

Con una red de usuario y usando una ip específica, se puede usar lo siguiente

```
docker run -p 8000:80 \
-p 443:443 \
-p 2222:22 \
-v ./.gitlab/config:/etc/gitlab \
-v ./.gitlab/data:/var/opt/gitlab \
--net <user_net_name> --ip <ip> \
-d gitlab/gitlab-ce
```

Para ingresar por primera vez, se usa el usuario `root` y la contraseña se obtiene de un archivo ejecutando el siguiente comando

```
docker exec -it 6befb2ecb255 cat /etc/gitlab/initial_root_password
```

Para subir un repositorio se usa

```
git init
git commit -m "<commit_message>"
git branch -M main
git remote add origin git@<docker_ip>:<user>/<repo_name>
git push -u origin main
```

Si se tiene un problema al clonar o subir repositorios, se puede configurar una conexión ssh como la siguiente en el archivo `~/.ssh/config`

```
Host gitlab
    HostName 10.1.0.64
    User git
    Port 2222
```

o se puede hacer usando toda la URL ssh del repositorio, como

```
git clone ssh://git@10.1.0.64:2222/<username>/repo.git
```

o

```
git clone git@10.1.0.64:2222:<username>/repo.git
```