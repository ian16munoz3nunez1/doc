# Gestión de paquetes en openSUSE

- `zypper update` para actualizar el sistema.
- `zypper search --intalled-only` para mostrar los paquetes instalados.


# Instalación de paquetes básicos

- `zypper install iputils` para instalar herramientas de red.
- `zypper install net-tools-deprecated` para instalar herramientas de red.
- `zypper install gcc-g++` para instalar el compilador g++.
- `zypper install go` para instalar golang.


# Creando usuario con sudo habilitado

1. `zypper install sudo`.
2. `zypper install system-group-wheel`.
3. `zypper install system-user-mail`.
4. `useradd -m -d /home/<username> -s /usr/bin/<shell>`.
5. `passwd <username>`.
6. `usermod -aG wheel <username>`.
7. Agregar `%wheel ALL=(ALL:ALL) ALL` a `/etc/sudoers`.