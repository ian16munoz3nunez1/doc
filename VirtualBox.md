Para instalar ***VirtualBox en linux*** se ejecuta el siguiente proceso

```
sudo apt update
sudo apt full-upgrade -y
[ -f /var/run/reboot-required ] && sudo reboot -f
curl -fsSL https://www.virtualbox.org/download/oracle_vbox_2016.asc|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/oracle_vbox_2016.gpg
curl -fsSL https://www.virtualbox.org/download/oracle_vbox.asc|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/oracle_vbox.gpg
echo "deb [arch=amd64] https://download.virtualbox.org/virtualbox/debian bullseye contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list
sudo apt update
sudo apt install -y dkms
sudo apt install -y virtualbox virtualbox-ext-pack
sudo apt-get install virtualbox-guest-additions-iso
```

Si hay problemas al arrancar las VMs, se puede probar lo siguiente:

1. `uname -r` para ver el release del kernel.
2. `sudo apt-get update` y `sudo apt-get upgrade`
3. `sudo apt-get install build-essential` para compilar elementos necesarios.
4. `sudo apt-get install linux-headers-$(uname -r)` para instalar los headers para el kernel actual.
5. `sudo modprobe vboxdrv` y `sudo modprobe vboxnetflt` para configurar los módulos de VirtualBox.
6. `sudo usermod -aG vboxusers <username>` para agregar un usuario al grupo de ***VirtualBox***
7. Si se utiliza `kvm` también puede dar problemas, esto se soluciona eliminando el módulo con `modprobe -r kvm` (se puede ver la lista de módulos con el nombre `kvm` usando `lsmod | grep kvm`)

También se puede intentar, desde la máquina virtual:

1. `sudo usermod -aG vboxsf $(whoami)`
2. Reiniciar la máquina virtual