# Comando `ping`

- `ping <IP>` para realizar una solicitud ICMP a un host.
- `ping -c4 <IP>` para enviar solamente 4 paquetes a un host.


# Información de la red

- `ifconfig` o `ip a` para ver información de red del equipo.
- `ip addr show <iface>` para mostrar informacion de una interfaz de red.
- `ip neigh` muestra los dispositivos vecinos.
- `hostname -f|i|a` para conocer información de nuestro host.
- `route -n` muestra información de las tablas de enrutamiento de IP.
- `ss -4` para mostrar solo los sockets de versión IPv4.
- `traceroute <host>` para seguir la ruta de paquetes a un host.
- `sudo netstat -plnt` para mostrar los puertos abiertos.
- `curl ifconfig.me`, `ifconfig.me/all`, `curl -4 ifconfig.me`, `curl icanhazip.com` o `curl -4 icanhazip.com` para tener información pública del equipo.


# Habilitar y deshabilitar interfaces de red

- `sudo ip link set <iface> up` para activar una interfaz de red.
- `sudo ip link set <iface> down` para desactivar una interfaz de red.
- `sudo ifconfig <iface> down` para matar una interfaz de red.
- `sudo ifconfig <iface> up` para levantar una interfaz de red.


# Creando una interfaz `tuntap`

```bash
sudo ip tuntap add dev my-tap mode tap user "$(id -un)"
sudo ip link set dev my-tap master <existing network>
sudo ip link set dev my-tap up
```


# Configuración de direcciones de interfaces

- `sudo ip addr add <ip_address>/<netmask> broadcast <broadcast> scope global noprefixroute dev <iface>` para agregar una ip a una interfaz de red.
- `sudo ip addr del <ip_address>/<netmask> dev <iface>` para eliminar la ip de una interfaz.
- `sudo ifconfig <iface> <ip_address> netmask <netmask> broadcast <broadcast>` para agregar una direccion ip a una interfaz de red.
    - `sudo ifconfig wlan0 192.168.1.64 netmask 255.255.255.0 broadcast 192.168.1.255` como ejemplo.
    - `sudo ifconfig eth1 192.168.4.4` para configurar una ip en una interfaz ethernet.
- `sudo route add default gw <gateway> <iface>` para cambiar la puerta de enlace.
    - `sudo route add default gw 192.168.1.1 wlan0` como ejemplo.


# DHCP

- `sudo dhclient -r` para liberar la direccion ip actual.
- `sudo dhclient` para renovar una direccion ip.


# Servicios de red

- `sudo service networking restart` para reiniciar el servicio de red.
- `sudo netplan apply` para aplicar cambias a sistemas que soportan `netplan`
- `sudo systemctl restart NetworkManager` para reiniciar el gestor de redes para sistemas que soportan `NetworkManager`


# Solo para interfaces inalámbricas

- `iwconfig` para ver información de la red a la que estamos conectados.
- `iwgetid` para conocer el essid de la red a la que estamos conectados.
- `iwlist` para ver información de la red.
- `nmcli dev wifi` para ver una lista de redes wifi disponibles.
- `nmcli -f ALL dev wifi` para ver una lista más detallada de las redes disponibles.
- `nmcli -m multiline -f ALL dev wifi` muestra información de las redes disponibles en un formato multilinea.


# Firewall `ufw`

- `sudo ufw enable` habilita el firewall `ufw` de linux.
- `sudo ufw disable` deshabilita el firewall `ufw` de linux.
- `sudo ufw reset` para reiniciar el firewall.
- `sudo ufw allow <port>/[tcp/udp]` permite conexiones desde el puerto `<port>`.
- `sudo ufw allow <port1>:<port2>/[tcp/udp]` permite conexiones en un rango de puertos.
- `sudo ufw allow from <ip_address>` permite la conexion desde la ip `<ip_address>`.
- `sudo ufw allow from <ip_address> to any port <port>/[tcp/udp]` para permitir la conexion de una ip especifica a un puerto especifico.
- `sudo ufw allow from <prefix>/<netmask>` para permitir acceso a una subred.
- `sudo ufw allow in on <net_iface>` para permitir conexiones desde una interfaz de red especifica.
- `sudo ufw deny <port>/[tcp/udp]` niega conexiones desde el puerto `<port>`.
- `sudo ufw deny <port1>:<port2>/[tcp/udp]` niega conexiones en un rango de puertos.
- `sudo ufw deny from <ip_address>` niega la conexion desde la ip `<ip_address>`.
- `sudo ufw deny from <ip_address> to any port <port>/[tcp/udp]` para negar la conexion de una ip especifica a un puerto especifico.
- `sudo ufw deny from <prefix>/<netmask>` para negar acceso a una subred.
- `sudo ufw deny in on <net_iface>` para negar conexiones desde una interfaz de red especifica.
- `sudo ufw delete` elimina una regla aplicada a un puerto.
- `sudo ufw status` muestra el estado del firewall y sus reglas.
- `sudo ufw status numbered` muestra las reglas enumeradas del firewall.
- `sudo ufw status verbose` para ver el estado del firewall.
- `sudo ufw default [allow/deny] [incoming/outgoing]` para permitir o denegar las conexiones de entrada o salida.


# Archivos de configuración

## `/etc/network/interfaces`

Para configurar este archivo se crean archivos como los siguientes:

```conf
auto eth0  
iface eth0 inet static  
   address 10.0.3.64/24  
   gateway 10.0.3.1  
   dns-nameservers 8.8.8.8 1.1.1.1
```


## `/etc/netplan/`

Dentro de este directorio se encuentran los archivos de configuracion nombrados con su `UUID`, para saber a que red pertenecen se ejecuta

```bash
nmcli -f NAME,UUID connection show
```

Este comando muestra una lista de las redes a las que se ha conectado el equipo, para leer el archivo se usa el `UUID` asignado a la red, por ejemplo:

```bash
rpinet                           6d611dcb-ef5d-444f-b716-e94cf08f2b47  wifi      --
```

El `UUID` de `rpinet` es `6d611dcb-ef5d-444f-b716-e94cf08f2b47`, entonces su archivos es: `90-NM-6d611dcb-ef5d-444f-b716-e94cf08f2b47.yaml`, y su contenido es:

```yaml
network:  
 version: 2  
 wifis:  
   NM-6d611dcb-ef5d-444f-b716-e94cf08f2b47:  
     renderer: NetworkManager  
     match:  
       name: "wlp2s0"  
     addresses:  
     - "4.4.0.64/24"  
     dhcp6: true  
     access-points:  
       "rpinet":  
         auth:  
           key-management: "psk"  
           password: "rp1_N37!"  
         networkmanager:  
           uuid: "6d611dcb-ef5d-444f-b716-e94cf08f2b47"  
           name: "rpinet"  
           passthrough:  
             ipv4.address1: "4.4.0.64/24,4.4.0.1"  
             ipv4.method: "manual"  
             ipv6.addr-gen-mode: "default"  
             ipv6.ip6-privacy: "-1"  
             proxy._: ""  
     networkmanager:  
       uuid: "6d611dcb-ef5d-444f-b716-e94cf08f2b47"  
       name: "rpinet"
```


## `/etc/NetworkManager/system-connections/`

Dentro de este directorio se encuentran los archivos de configuración de cada red inalámbrica a la que se conecta el equipo, lucen así:

```conf
[connection]
id=<connectionID>
uuid=<uuid>
type=wifi
timestamp=1716697291

[wifi]
mode=infrastructure
ssid=<ssid>

[wifi-security]
key-mgmt=wpa-psk
psk=<password>

[ipv4]
method=manual
address1=<address>/<netmask>,<gateway>
address1=192.168.1.64/24,192.168.1.1

[ipv6]
addr-gen-mode=stable-privacy
ip6-privacy=2
method=auto

[proxy]
```


## `/etc/hosts`

En este archivo se asigna nombre a una dirección `ip`:

```conf
127.0.0.1       localhost
127.0.1.1       ian.kali        ian
192.168.1.128   rpi
192.168.1.100   win10
```

Esto es muy útil para que el sistema relacione direcciones `ip` para que sea más fácil utilizarlas, por ejemplo, para conectarse por `ssh` a 192.168.1.128, sería:

```bash
ssh <user>@rpi
```