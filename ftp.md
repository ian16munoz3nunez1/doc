Instalar para debian con

```bash
apt-get install vsftpd
```

Agregar las líneas:

```
write_enable=YES
pasv_min_port=30000
pasv_max_port=40000
seccomp_sandbox=NO # Para alpine
```

al archivo `/etc/vsftpd.conf`

- `wget ftp://<user>:<password>@<hostname>/path/to/file` para descargar un archivo de un servidor ftp.
- `wget -r ftp://<user>:<password>@<hostname>/path/to/dir` para descargar todo un directorio de un servidor ftp.
- `curl -u <user>:<password> -T /path/to/file ftp://remote/path/` para subir un archivo al servidor con `curl`


# Alpine

![[Alpine#ftp]]
