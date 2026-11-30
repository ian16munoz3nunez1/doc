Repositorio creado para documentación


## shell

- [[shell#Gestión de paquetes|Gestión de paquetes]]
- [[shell#Administración de sistema|Administración de sistema]]
- [[shell#Fecha y hora|Fecha y hora]]
- [[shell#Gestión de usuarios|Gestión de usuarios]]
- [[shell#Comandos básicos|Comandos básicos]]
	- [[shell#Lista de archivos y directorios|Lista de archivos y directorios]]
	- [[shell#Enlaces|Enlaces]]
	- [[shell#Archivadores|Archivadores]]
		- [[shell#Encriptación de archivadores|Encriptación de archivadores]]
	- [[shell#Búsqueda de archivos|Búsqueda de archivos]]
	- [[shell#Ejecución de comandos y scripts automática|Ejecución de comandos y scripts automática]]
	- [[shell#Gestión de servicios|Gestión de servicios]]
	- [[shell#Gestión de dispositivos, discos e imágenes| Gestión de dispositivos, discos e imágenes]]
	- [[shell#Dispositivos y drivers| Dispositivos y drivers]]
	- [[shell#Metadatos de archivos| Metadatos de archivos]]


# Puertos

## Puertos más usados

- 21: ftp
- 22: ssh
- 23: telnet
- 25: smtp
- 53: dns
- 80: http
- 2049: nfs
- 3306: MariaDB
- 5900: vnc


## Puertos recomendados para permitir en ***ufw***

- 21: ftp
- 22: ssh
- 25: smtp
- 80: http
- 1714-1764: kdeconnect
    - 1716
    - 1739
- 2049: nfs
- 3306: MariaDB
- 5900: vnc
- 7236: gnome-network-displays


# paths

- Configuración de variables de entorno y sistema `~/.zshrc`.
- Configuración de _**ssh**_ `~/.ssh/`
- Configuración de _**vim**_ `~/.vimrc`.
- Lanzar archivos en el arranque `~/.config/autostart/`.
- Configuración de interfaces de red `/etc/network/interfaces`.
- Configuración de _**apt**_ `/etc/apt/`.
- Configuración de redes Wi-Fi `/etc/NetworkManager/system-connections/`.
- Configuración de _**lightdm**_ `/etc/lightdm/`.
- Configuración de _**SAMBA**_ `/etc/samba/smb.conf`.
- Lanzadores `/usr/share/applications/`.
- Diseño de sistema e iconos `/usr/share/icons`.
- Hosts registrados en el dispositivo `/etc/hosts`.
- Brillo de pantalla `/sys/class/backlight/intel_backlight/`.
- Datos guardados de _**PPSSPP**_ `~/.var/app/org.ppsspp.PPSSPP/config/ppsspp/PSP/SAVEDATA/`.
- Archivos necesarios para _**xemu**_ `~/.var/app/app.xemu.xemu/data/xemu/xemu/`.
- Para variables de entorno `/etc/profile`, `/etc/environment` y `/etc/environment.d/`.
- Para menus de _**Kando**_ `~/.var/app/menu.kando.Kando/config/kando/menus.json`
- Para configurar _**Kate**_ `~/.config/kate/`