Para instalar _**Qemu**_ se necesitan descargar los siguientes paquetes:

```
sudo apt-get install qemu-utils qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
```

Para correr _**Qemu**_ desde una imagen _**.iso**_ se puede usar el siguiente comando:

```
qemu-system-x86_64 -m 4G -smp 2 --enable-kvm -name '<name>' -boot d -cdrom /path/to/file.iso
```

Para instalar un sistema en un archivo de disco duro virtual:

```
qemu-system-x86_64 -m 4G -smp 2 --enable-kvm -name '<name>' -boot d -hda /path/to/file.qcow2 -cdrom /path/to/file.iso
```

Para arrancar un sistema desde un disco duro virtual:

```
qemu-system-x86_64 -m 4G -smp 2 --enable-kvm -name '<name>' -boot c -hda /path/to/file.qcow2
```

Para crear discos virtuales se usa:

```
qemu-img create -f qcow2 <image_name>.qcow2 32G
```

Para ver la información del disco virtual:

```
qemu-img info <imagename>.qcow2
```


# Acceso a internet

El comando para ejecutar la VM con acceso a internet tipo _**NAT**_ es:

```
qemu-system-x86_64 -m 8G -smp 3 -enable-kvm -name '<vm_name>' -boot c -hda </path/to/.qcow2/file> -device e1000,netdev=n1 -netdev user,id=n1
```

# Carpeta compartida

Para ejecutar la VM con una carpeta compartida con el anfitrión y el invitado se crea primero la carpeta en el anfitrión, después se ejecuta el comando de _**Qemu**_ con:

```
qemu-system-x86_64 -m 8G -smp 3 -enable-kvm -name '<vm_name>' -boot c -hda </path/to/.qcow2/file> -virtfs local,id=<folders_id>,path=</path/to/shared/folder>,security_model=passthrough,mount_tag=<mount_tag>
```

En el invitado, ejecutar el siguiente comando para montar la carpeta compartida:

```
sudo mount -t 9p -o trans=virtio,defaults,_netdev <mount_tag> </mount/point>
```

Para montar la carpeta virtual al iniciar el sistema se puede agregar lo siguiente al archivo `/etc/fstab`:

```
<mount_tab> </mount/point> 9p trans=virtio,defaults,_netdev 0 0
```


# Conexión a una red

Para conectar la máquina virtual a una red local primero se crea una tarjeta de red tipo puente con

```bash
sudo ip tuntap add dev tap-win mode tap user "$(id -un)"  
sudo ip link set dev tap-win master lxcbr0  
sudo ip link set dev tap-win up
```

Después se ejecuta lo siguiente para conectarse a la red puente

```bash
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 4G -drive file=/home/ianemn/.qemu/windows10.qcow2 -cdrom /home/ianemn/.os/  
Win10_22H2_English_x64v1.iso -boot once=d -nic tap,ifname=tap-win,script=no,downscript=no,model=e1000e -name 'Win10'
```

Una versión corta es

```bash
qemu-system-x86_64 -enable-kvm -cpu host -smp 3 -m 8G -boot c -hda windows10.qcow2 -nic tap,ifname=ta  
p-win,script=no,downscript=no,model=e1000e -name 'Win10'
```


# Audio

Para habilitar el driver de audio

```
-audio driver=pipewire,model=hda
```

De manera mas explícita

```
-audiodev pipewire,id=snd0 \
   -device ich9-intel-hda \
   -device hda-duplex,audiodev=snd0
```

Con PulseAudio

```
-audiodev pa,id=snd0 \
   -device intel-hda -device hda-duplex,audiodev=snd0
```

AC97, para sistemas antiguos como Windows XP:

```
-audiodev pa,id=snd0 -device AC97,audiodev=snd0
```

virtio-sound (QEMU 8.2+), con invitado Linux reciente:

```
-audiodev pipewire,id=snd0 -device virtio-sound-pci,audiodev=snd0
```

Para ver los backends y dispositivos que soporta tu versión:

```
qemu-system-x86_64 -audiodev help
qemu-system-x86_64 -device help | grep -i -E "hda|ac97|sound"
```
