# Gestión de paquetes en Debian

- `apt-get update` para actualizar los repositorios.
- `apt-get upgrade` para actualizar los paquetes del sistema.
- `apt-get autoremove` para desinstalar los paquetes innecesarios.
- `apt-cache showpkg <package>` para mostrar información de un paquete.
- `apt-file search /usr/bin/<command>` para mostrar a que paquete pertenece un comando.
- `apt list --installed` para mostrar los paquetes instalados.
- `apt list --installed | grep <package>` para buscar un paquete descargado.
- `apt list --upgradable` para mostrar paquetes disponibles para actualizar.
- `apt policy <package>` para ver el estado de un paquete.
- `dpkg -i <file>.deb` para instalar archivos deb locales.
- `dpkg-query -W <package>` para mostrar la versión de un paquete instalado.
- `dpkg -S $(which <command>)` o `dpkg -S /usr/bin/<command>` para conocer a que paquete pertenece un comando.


# Locales

- `locale` para ver la configuración del idioma del sistema.
- `dpkg-reconfigure locales` para configurar el idioma del sistema.