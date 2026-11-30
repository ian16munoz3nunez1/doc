# XAMPP

- `sudo /opt/lampp/lampp startmysql` para iniciar el servidor MySQL.
- `/opt/lampp/bin/mysql -u root -p` para iniciar MySQL como root.

# MariaDB

- `sudo apt install mariadb-server` para instalar el servidor y servicio de MariaDB
- `sudo mysql` luego de instalar MariaDB para entrar a mysql como root y configurar o crear nuevos usuarios, bases de datos y tablas.
- `CREATE USER '<user_name>'@'<host>' IDENTIFIED BY '<password>';` para crear un nuevo usuario.
- `GRANT ALL PRIVILEGES ON <database>.<table> TO '<user_name>'@'<host>';` para dar todos los permisos a un usuario a ciertas bases de datos y tablas.
- `SELECT user, host FROM mysql.user` para ver los usuarios y sus hosts como root
- `FLUSH PRIVILEGES;` luego de crear un nuevo usuario para refrescar la tabla y que los cambios tomen efecto.
- `mysql -u <user_name> -p` para ingresar como un usuario especifico.
- `mysql -h <host_address> -u <user_name> -p` para ingresar como un usuario especifico a un servidor remoto.

# Configurar conexión remota a la base de datos

1. En el servidor, buscar el archivo `/etc/mysql/mysql.conf.d/mysqld.cnf` o `/etc/mysql/mariadb.conf.d/50-server.cnf` o buscar la cadena `bind-address` en el directorio `/etc/mysql/` y cambiar el valor de `bind-address` de `127.0.0.1` a `0.0.0.0`.
2. Reiniciar el servicio de `mysql` o `mariadb`.
3. Habilitar el puerto de _**MySQL**_ en el firewall `ufw` con el comando `sudo ufw allow from <ip_address> to any port 3306` o `sudo ufw allow 3306` (Esto en caso de tener el firewall instalado y activado).