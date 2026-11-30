LVM (Logical Volume Manager) es útil para expandir el espacio de un disco insertando más unidades de almacenamiento

Para hacer esto, es muy sencillo iniciando con una instalación con LVM configurado. Los pasos a seguir son los siguientes (la unidad `/dev/sdb` se utiliza como ejemplo para el nombre de la unidad, se debe sustituir por el nombre correcto que se muestra en el sistema):

1. Insertar/conectar la unidad de almacenamiento
2. Listar los grupos de volúmenes con `vgs` (opcional)
3. Listar los volúmenes físicos con `pvs` (opcional)
4. Listar los volúmenes lógicos con `lvs` (opcional)
5. Crear un volumen físico con `pvcreate /dev/sdb`
6. Extender el grupo de volumen con `vgextend <vg_name> /dev/sdb`
7. Extender el volumen lógico con `lvextend -l +100%FREE /dev/<vg_name>/<lv_name>`
8. Redimensionar el sistema de archivos con `resize2fs /dev/<vg_name>/<lv_name>`
9. (Opcional) XFS requiere que la partición esté montada y se suele indicar el punto de montaje como `/`
10. Revisar el tamaño de disco con `df -h`
