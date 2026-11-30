# Gestión de servicios

- `sudo service --status-all` para listar los servicios que se están ejecutando.
- `sudo systemctl disable <service_name>` para deshabilitar un servicio.
- `sudo systemctl enable <service_name>` para habilitar un servicio.
- `sudo systemctl list-unit-files --type service --all` para mostrar todos los servicios.
- `sudo systemctl | grep running` para ver los servicios que se están corriendo.


# Crear un servicio

Se puede crear un servicio de la siguiente forma:

1. Crear el archivo del servicio en:

```shell
sudo vim /etc/systemd/system/myservice.service
```

2. Configurar el archivo del servicio

```ini
[Unit]
Description=<service description>
After=network.target

[Service]
ExecStart=</path/to/bin/file>
WorkingDirectory=</work/directory/for/service>
Restart=always
User=<username>

[Install]
WantedBy=multi-user.target
```

3. Reiniciar ***systemd*** con

```shell
sudo systemctl daemon-reload
```

4. Habilitar el servicio con

```shell
sudo systemctl enable --now myservice.service
```

5. Para verificar el estado

```shell
sudo systemctl status myservice.service
```

6. Para diagnosticar algún problema

```shell
sudo journalctl -u myservice.service -n 50 -f
```


