
- `kdeconnect-cli --list-devices` para ver los dispositivos disponibles en KDE Connect.
- `kdeconnect-cli -d <device_id> --share <files>` para compartir archivos por KDE Connect.
- `kdeconnect-cli -d $(kdeconnect-cli -a --id-only) --share <files>` para compartir archivos a los dispositivos disponibles.
- `sudo ufw allow 1714:1764/tcp` y `sudo ufw allow 1714:1764/udp` para habilitar los puertos usados por KDE connect.
