Instalar wine con

```
sudo apt-get install wine wine64 winetricks
dpkg --add-architecture i386 && apt-get update && apt-get install wine32:i386
```

Ejecutar `winecfg /v win10` para configurar _**wine**_ con la versión de _**Windows 10**_, al ejecutar `winecfg /v` se muestran las versiones disponibles

Si se desea crear una configuración extra se puede hacer el siguiente proceso

Configurar _**wine**_ con los siguientes comandos

```
mkdir -p ~/c/prefix
export WINEPREFIX=$HOME/c/prefix
export WINEARCH=win32
export WINEPATH=$HOME/c
wineboot --init winetricks
```

Y agregar

```
export WINEPREFIX=$HOME/c/prefix
export WINEARCH=win32
export WINEPATH=$HOME/c
```

a `~/.bashrc` o `~/.zshrc`

- `winetricks list-download` para listar todos los paquetes disponibles para instalacion
- `winetricks apps list` para listar todas las aplicaciones disponibles para descargar
- `winetricks dotnet45` para instalar ***.NET***
- `winetricks cmd` para instalar ***cmd*** y ejectutar con `wine cmd`
- `winetricks npp` para instalar ***Notepad++***
- `wine uninstaller` para gestionar los paquetes de wine
- Instalar [wine-mono](https://github.com/wine-mono/wine-mono) e instalar con `wine msiexec /i <filename>.msi` o ejecutando `wine uninstaller`, seleccionando instalar y el archivo de ***wine-mono***