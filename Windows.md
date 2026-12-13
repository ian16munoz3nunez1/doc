# Ejecución de scripts

Para habilitar la ejecucion de scripts `.ps1` en powershell se ejecuta

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```


# UAC

Para deshabilitar el control de cuentas de usuarios se tiene que cambiar el valor de `EnableLUA` a 0.

![[src/uac.png]]


# Windows activation

Para quitar la marca de agua sobre la activación de `Windows` se cambia el siguiente valor desde el editor del registro

![[activateWindows.png]]


# Autologin

Para activar el autologin en windows primero se tiene que asignar el valor de `DevicePasswordLessBuildVersion` a 0

![[src/passwordless.png]]

Después, se ejecuta el comando `netplwiz` para terminar de activar el inicio de sesión automático

![[autologin.png]]

Se desmarca el checkbox con la opción **Los usuarios deben escribir su nombre y contraseña para usar el equipo** al presionar **Aplicar** se abre una nueva ventana en la que se tienen que ingresar las credenciales del usuario con el que se quiere iniciar sesión automáticamente

![[autologinCredentials.png]]

al pulsar **Aceptar** y cerrar las ventanas, se iniciará la sesión del usuario automáticamente al reiniciar o en la próxima vez que se encienda el equipo.


# Run boot

Para ejecutar archivos al arrancar el sistema se ejecuta

```
reg add HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run /v <value_name> /t REG_SZ /d "<file_name>" /f
```

Para eliminar el valor del _**regedit**_ se ejecuta

```
reg delete HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run /v <value_name> /f
```


# ssh

Instalar el servidor `OpenSSH` para ***Windows***. Se puede usar
```powershell
Get-WindowsCapability -Online -Name open*
```
para listar las aplicaciones disponibles.

Después se ejecuta
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server
```
para instalar el servidor SSH en Windows 10.

Se puede usar
```
Get-Service -Name ssh*
```
para ver el estado del servicio.

Después se ejecuta
```powershell
Set-Service sshd -StartupType Automatic
```
para arrancar el servicio al iniciar el sistema.

Por último, se ejecuta
```powershell
Start-Service sshd
```
para iniciar el servicio.

## root ssh

Ejecutar lo siguiente en `powershell` como administrador para permitir la conexión vía `ssh` con permisos de administrador:

```
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name "DefaultShellCommandOption" -Value "/c" -PropertyType String -Force
```

```
# El comando clave para deshabilitar la restricción de UAC sobre SSH:
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "LocalAccountTokenFilterPolicy" -Value 1 -PropertyType DWord -Force
```

```
Restart-Service sshd
```

Una vez hecho esto, conectarse remotamente y ejecutar lo siguiente para verificar que de verdad se tienen permisos de administrador

Para `cmd/dos`

```
net session
```

Para `powershell`

```
(([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)[Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

Para configurar la comunicación basada en llaves ssh, primero, moverse con `powershell` en administrador a la ruta `C:\ProgramData\ssh` y abrir el archivo `sshd_config` con notepad ejecutando

`notepad sshd_config`

Revisar que las siguientes líneas están comentadas

```
PubkeyAuthentication yes
AuthorizedKeysFile	.ssh/authorized_keys
```

Comentar las siguientes líneas en el archivo

```
#Match Group administrators
#       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

Ejecutar lo siguiente para crear el archivo `authorized_keys`

```
New-Item -ItemType File -Path $HOME\.ssh\authorized_keys -Force
```

Desactivar la herencia de permisos para el archivo `authorized_keys` con

```
icacls "$HOME\.ssh\authorized_keys" /inheritance:r
```

Dar acceso total solo al sistema y al usuario actual con

```
icacls "$HOME\.ssh\authorized_keys" /grant:r "NT AUTHORITY\SYSTEM:(F)"
icacls "$HOME\.ssh\authorized_keys" /grant:r "${env:USERNAME}:(F)"
```

Reiniciar el servicio de `ssh`

```
Restart-Service sshd
```


# firewall

Para deshabilitar el firewall

```bat
netsh advfirewall set allprofiles state off
```

Para habilitar

```bat
netsh advfirewall set allprofiles state on
```