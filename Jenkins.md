Para inicializar un servidor con ***Jenkins*** se ejecuta

```
docker pull jenkins/jenkins
```

Se crea un volumen para ***Docker***

```
docker volume create jenkins_home
```

Para arrancar el servidor

```
docker run --name jenkins -p 8888:8080 -v jenkins_home:/var/jenkins_home --net my_net --ip 10.1.0.32 -d jenkins/jenkins
```

# Setup

1. Ingresar `initial admin password` ejecutando el comando en el Docker/Server de Jenkins

```
docker exec <docker_hash/docker_name> cat /var/jenkins_home/secrets/initialAdminPassword
```

2. Crear una cuenta root

![[src/jenks0.png]]

3. Asignar a 0 el numero de `Executors` en el nodo `Built-in Node`

![[jenks1.png]]

4. ***Crear un nuevo usuario***
5. Crear una `ssh key` con el siguiente comando ejecutandolo en el Docker/Server de Jenkins

```
ssh-keygen -t ecdsa
```

6. Ir a `Manage Jenkins > Credentials > Global Credentials` y crear una nueva credencial

![[jenks2.png]]

- Usar `SSH Username with private key` como `kind`
- Usar el scope `Global`
- Insertar 0 al `ID`
- Agrega tu descripcion
- Ingresa `jenkins` para el `Username`
- Inserta la llave ssh que se encuentra en el archivo `~/.ssh/id_ecdsa` del Docker/Server de Jenkins en el campo `Private Key`

Agregar tambien el contenido del archivo `~/.ssh/id_ecdsa.pub` a GitHub creando una nueva `ssh key` y probando la conexión por ssh a GitHub con `ssh git@github.com` desde el Docker/Server Jenkins

7. Creando un ***Nodo***

a. Crear un nuevo host con un usuario `jenkins` usando Docker, una maquina virtual u otro metodo

b. Copiar la `ssh key` al nuevo nodo desde el Docker/Server de Jenkins usando el comando

```
ssh-copy-id jenkins@<host_ip>
```

en el proceso del comando, ingrear la contraseña del usuario `jenkins` del nuevo host

Probar la conexión con `ssh jenkins@<host_ip>`

Tambien agregar la `ssh key` del host del agente a GitHub copiando el contenido del archivo `~/.ssh/id_ecdsa.pub` a GitHub creando una nueva `ssh key`

c. Ir a `Manage Jenkins > Nodes > New Node`

![[jenks3.png]]

![[jenks4.png]]

- Remote root directory: el directorio del nuevo host para el _**Nodo**_
- Labels: este campo es para ser reconocido por los Jobs en los proximos pasos

![[jenks5.png]]

- Usage: para limitar el uso del nodo (En este caso solo puede ser usado por `jobs` que usen la etiqueta `agent0`
- Launch method: el metodo para crear el build o lanzar el codigo (En este caso `Launch agents via SSH`)
- Host: IP del nuevo host
- Credentials: la credencial creada con la `ssh key` del Docker/Server de Jenkins
- Host Key Verification Strategy: Se usa la verificacion por archivo `known_hosts` para validar la conexion segura
- Availability: Mantener el agente en linea lo mas posible

8. Creando un _**Job**_

a. En la página principal de Jenkins, hacer click en `New Item`

![[jenks6.png]]

b. Agrega el nombre del nuevo _**Job**_ y selecciona `Freestyle Project`

![[jenks7.png]]

c. Agregar la descripcion del _**Job**_ y restringir su ejecucion al _**Nodo**_ `agent0` (en este ejemplo) para el campo `Restrict where this project can be run` se agrega la etiqueta del nodo que se quiere usar

![[jenks8.png]]

d. Seleccionar `Git` en `Source Code Management` y agregar la ruta del repositorio (en este caso es `git@github.com:ian16munoz3nunez1/redesNeuronales.git` y agregar la credencial `jenkins` para la conexión por `ssh`. En `Branch Specifier` cambiar el nombre `master` por `main`

e. Para ejecutar algun comando luego del clonado del repositorio en el agente, hacer click en `Add build step` y seleccionar la opcion que se prefiera, en el campo comando se ingresan los comandos que se desean ejecutar luego del build

f. Al dar click en `Save`, aparece el menu del _**Job**_ para ejecutarlo solo haz click en `Build Now`

# Triggering a build execution using


## Trigger builds remotely

1. Habilitar la opcion en la configuración del _**Job**_ y proporcionar un Token
2. Ir a `Username > Security`
3. Hacer click en `Add new token` e insertar el nombre de usuario
4. Guardar el Token en un lugar seguro, ya que una vez dando click en `Save` no se podra ver de nuevo
5. Ahora puedes enviar request a la API de Jenkins con el siguiente comando y URL

```
curl -X POST http://<jenkins_ip>:<jenkins_port>/job/<job_name>/build?token=<TOKEN_NAME> --user "<username>:<api_token>"
```

6. Si se usa un servidor git local, como en una RaspberryPi, se puede usar el hook de git `post-receive` para enviar la solicitud a la API de Jenkins con el comando `curl`