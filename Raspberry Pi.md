## Configuración

```bash
sudo raspi-config
```


## Pinout

```bash
pinout
```


## hotspot

Para crear un hotspot en una RaspberryPi se pueden seguir los siguientes pasos:

1. `nmcli device` para listar las redes disponibles
2. `systemctl status NetworkManager` para ver el estado del servicio (opcional)
3. `systemctl enable NetworkManager` para habilitar el servicio al arrancar (opcional)
4. `systemctl start NetworkManager` para iniciar el servicio (opcional)
5. `sudo nmcli device wifi hotspot ssid rpinet password rp1_N37! ifname wlan0` para crear la nueva red como hotspot
6. `nmcli connection show` para mostrar una lista de redes y sus **UUIDs**
7. `nmcli device status` igual que `nmcli device`
8. Para configurar que la red hotspot inicie al arrancar el sistema

```
nmcli connection modify <net_UUID> connection.autoconnect yes
nmcli connection modify <net_UUID> connection.autoconnect-priority 100
```

9. Para configurar el hotspot como **AP (Access Point)** (opcional)

```
sudo nmcli connection modify <net_UUID> 802-11-wireless.mode ap
sudo nmcli connection modify <net_UUID> 802-11-wireless.band bg
```

10. Como seguridad extra (opcional)

```
sudo nmcli connection modify <net_UUID> 802-11-wireless-security.key-mgmt wpa-psk
sudo nmcli connection modify <net_UUID> 802-11-wireless-security.psk "rp1_n37!"
```

11. Para configurar las IPs del hotspot

```
sudo nmcli connection modify <net_UUID> ipv4.addresses "4.4.0.1/24"
sudo nmcli connection modify <net_UUID> ipv4.method shared
```

12. Para levantar el servicio de hotspot

```
nmcli connection up <net_UUID>
```