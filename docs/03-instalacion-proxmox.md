# 03-instalacion-proxmox

## Objetivo

El objetivo de la fase 3 es instalar Proxmox VE dentro de una VM de VirtualBox, configurando la RAM, CPU, adaptadores RED correspondientes siguiendo el diagrama de red creado en la fase anterior y el almacenamiento .vdi. Para finalmente acceder a la web proxmox por la ip del nodo de proxmox desde el buscador.

## Procedimiento

### Fase 3. Instalacion de Proxmox

1-Instalar la iso de proxmox 9.2.2 y montarla en VirtualBox con sistema operativo Linux.

2-Desde VirtualBox, configurar los recursos de la VM (CPU de 2 nucleos, RAM de 8GB, ALMACENAMIENTO de 80GB) y sus adaptadores de red correspondientes (NAT y adaptador solo anfitrion).Una vez creada la mquina Proxmox activo la opcion Nested VT-x/AMD-V para poder realizar virtualizacion anidada, ademas el controlador SATA esta conectado al disco con la opcion virtio-scsi.

3-Dentro de la VM Proxmox, configurar la red del laboratorio: Desde la consola de la VM se edita /etc/network/interfaces para añadir vmbr1 sobre nic1 con 192.168.56.10/24 y se aplica con ifreload -a, vmbr1 hace de gateway de los invitados, con reenvío de IP y Red NAT hacia vmbr0, tal como indica la tabla.

4-Acceder al panel web de Proxmox mediante la ip configurada: Desde el navegador del equipo anfitrión: https://192.168.56.10:8006 (usuario root, reino «Linux PAM»)


### Fase 4. Configuración base del nodo
#### 1- Revisa dónde se guardará cada cosa.
**1.1 Identifica los discos del nodo**
La salida del comando lsblk muestra la estructura de almacenamiento de un servidor con Proxmox VE instalado sobre un disco principal (sda) de 80,5 GB, además de una unidad óptica virtual (sr0) de 1 GB. El disco principal está dividido en tres particiones físicas: sda1 (1007 KB) para el arranque heredado BIOS, sda2 (512 MB, montada en /boot/efi) para el arranque moderno UEFI, y sda3 (79,5 GB), que ocupa el resto del espacio y está gestionada mediante LVM (Logical Volume Manager). Dentro de este contenedor LVM (pve), el sistema reparte el almacenamiento en tres volúmenes lógicos principales: pve-swap (7,5 GB) destinado a la memoria de intercambio; pve-root (30 GB, en formato ext4 y montado en /), donde reside el sistema operativo Proxmox, sus configuraciones y las imágenes ISO; y pve-data (30,1 GB, compuesto internamente por los bloques de datos _tdata y metadatos _tmeta), que funciona como un almacenamiento LVM-Thin reservado exclusivamente para alojar los discos virtuales de las máquinas virtuales y contenedores.

El comando findmnt / confirma qué dispositivo está montado en el directorio raíz del sistema (/), indicando que su origen (SOURCE) es el volumen lógico /dev/mapper/pve-root, el cual utiliza el sistema de archivos ext4 (FSTYPE). Además, en la columna de opciones (OPTIONS) muestra que está montado en modo lectura y escritura (rw), con optimización de actualización de tiempos de acceso (relatime) y configurado para remontarse automáticamente en modo solo lectura si ocurre algún fallo grave en el disco (errors=remount-ro) con el fin de proteger la integridad de los datos.

El comando pvesm status muestra el estado y la capacidad de los almacenamientos configurados dentro de Proxmox VE, confirmando que ambos están operativos (active). Por un lado, el almacenamiento local es de tipo directorio (dir), está alojado en la partición raíz (pve-root), cuenta con una capacidad total aproximada de 29,3 GB (30771108 KiB) y tiene ocupado un 14,13 % (unos 4,15 GB utilizados por el propio sistema operativo, quedando unos 23,7 GB disponibles) para almacenar imágenes ISO, plantillas de contenedores y copias de seguridad. Por otro lado, local-lvm es de tipo lvmthin (correspondiente al volumen pve-data), dispone de unos 30,1 GB (31547392 KiB) totalmente libres (0.00% usado) y está reservado exclusivamente para alojar los discos virtuales de las futuras máquinas virtuales y contenedores.

El comando df -h muestra el espacio libre y ocupado en formato legible de todos los sistemas de archivos montados actualmente en el servidor. En él destacan principalmente la partición raíz (/dev/mapper/pve-root, montada en /), que dispone de 30 GB totales de los cuales 4,2 GB están ocupados (15 %) y 24 GB quedan libres; la partición de arranque UEFI (/dev/sda2, montada en /boot/efi), con 511 MB totales y solo 9,1 MB en uso (2 %); y el sistema de archivos virtual /dev/fuse (montado en /etc/pve, de 128 MB), utilizado específicamente por Proxmox para almacenar y sincronizar los archivos de configuración del clúster. El resto de entradas (udev, tmpfs y efivarfs) corresponden a sistemas de archivos temporales alojados en la memoria RAM y variables del firmware necesarios para el funcionamiento interno del sistema operativo, por lo que apenas consumen espacio.

Tras ejecutar los comandos de gestión de volúmenes físicos, grupos y volúmenes lógicos (pvs, vgs y lvs), se identifica que toda la estructura LVM reside sobre la partición física /dev/sda3 (con un tamaño total de 79,50 GiB y 9,88 GiB sin asignar en el grupo de volúmenes pve). Dentro de este grupo se localizan los siguientes elementos clave:

    • Volumen del sistema: Corresponde al volumen lógico root (pve-root), de tipo linear con un tamaño asignado de 29,98 GiB, donde se encuentra montado el directorio raíz (/) del hipervisor Proxmox VE.

    • Thin pool: Corresponde al volumen lógico data (pve-data), configurado como thin-pool con una capacidad de 30,09 GiB para alojar los discos virtuales. Su porcentaje de ocupación de datos (Data%) es del 0.00 % (aún no contiene discos virtuales asignados) y el uso de metadatos (Meta%) es del 1.58 %, lo que refleja únicamente la ocupación del propio pool de aprovisionamiento ligero y no el espacio libre interno de las máquinas virtuales.

Tabla resumen de almacenamiento y VDI asociado:

| Dispositivo / Volumen | Tamaño | Tipo / Partición | Uso / Punto de montaje | VDI / Disco virtual asociado |
| :--- | :--- | :--- | :--- | :--- |
| `/dev/sda` | 80,5 GiB | Disco físico / virtual | Unidad principal de almacenamiento del nodo Proxmox | Disco duro principal de la VM `pve-alfonso` |
| `/dev/sda1` | 1007 KiB | Partición (BIOS boot) | Arranque heredado (GRUB / Legacy BIOS) | Contenido dentro del disco principal de `pve-alfonso` |
| `/dev/sda2` | 512 MiB | Partición (`vfat`) | Partición de arranque UEFI (`/boot/efi`) | Contenido dentro del disco principal de `pve-alfonso` |
| `/dev/sda3` | 79,50 GiB | Partición (`LVM2_member`) | Volumen físico (PV) que contiene el grupo `pve` (`9,88 GiB` libres) | Contenido dentro del disco principal de `pve-alfonso` |
| `pve-swap` | 7,55 GiB | Volumen lógico (`linear`) | Memoria de intercambio (`[SWAP]`) | Contenido dentro del disco principal de `pve-alfonso` |
| `pve-root` | 29,98 GiB | Volumen lógico (`linear` / `ext4`) | Sistema operativo Proxmox (`/`), ISOs y copias (`local`) | Contenido dentro del disco principal de `pve-alfonso` |
| `pve-data` | 30,09 GiB | Volumen lógico (`thin-pool`) | Almacenamiento *LVM-Thin* (`local-lvm`) para discos de VMs (`Data%: 0.00%`, `Meta%: 1.58%`) | Alojará los futuros discos virtuales (VMs/LXC), como el de `srv-aso` |
| `/dev/sr0` | 1024 MiB | Unidad óptica (`rom`) | Lectora de CD/DVD virtual | Imagen ISO de instalación de Proxmox VE |

**1.2 Relaciona cada almacenamiento con su contenido**
Tras revisar la configuración en Datacenter → Storage y contrastarla con la estructura de volúmenes del nodo `pve-alfonso`, se comprueba que ambos almacenamientos residen sobre el mismo disco físico virtual (`/dev/sda3`), pero utilizan *backends* distintos según el tipo de archivo que deben gestionar:

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `local` | Directory | `/var/lib/vz` (dentro de `/dev/mapper/pve-root`) | `/dev/sda` (partición `/dev/sda3`) | `Backup`, `Import`, `ISO image`, `Container template` | `23,68 GiB` (`24834388 KiB` según `pvesm status` / `24G` según `df -h`) |
| `local-lvm` | LVM-Thin | Grupo `pve`, thin pool `data` (`pve/data`) | `/dev/sda` (partición `/dev/sda3`) | `Disk image`, `Container` | `30,09 GiB` (`31547392 KiB` totalmente libres, `0.00%` usado) |
| Destino de copias | Directory *(por defecto en `local`)* | `/var/lib/vz/dump`  | `/dev/sda` (`/dev/sda3`) | `Backup` | `23,68 GiB` *(compartido con `local`)* |

Al acceder en el panel izquierdo a Nodo (`pve-alfonso`) → `local` → ISO Images, se habilita el botón Upload (Subir), permitiendo cargar archivos `.iso` directamente en el directorio `/var/lib/vz/template/iso`.

Un pool LVM-Thin (`local-lvm`) no sirve como carpeta para guardar una imagen ISO porque trabaja a nivel de bloque (block-level storage) y no dispone de un sistema de archivos formateado (como `ext4` o `XFS`) ni de una estructura de directorios montada donde el sistema operativo pueda almacenar ficheros convencionales. Cada volumen creado dentro de un thin pool es un dispositivo de bloque en bruto que se asigna directamente como disco duro virtual a una máquina virtual o contenedor, por lo que carece de jerarquía de carpetas para alojar archivos sueltos como ISOs, plantillas comprimidas o copias de seguridad.

Datacenter -> Storage
| Almacenamiento | Tipo | Contenido | Total | Usado | Libre |
|---|---|---|---|---|---|
| `local` | Directorio | ISOs, plantillas de contenedor y copias | ~29,3 GiB | ~4,1 GiB (14 %) | ~23,7 GiB |
| `local-lvm` | LVM-thin | Discos de máquinas y de contenedores | ~30,1 GiB | 0 % | ~30,1 GiB | 

**1.3 Prepara el destino de las copias**
Para habilitar un almacenamiento dedicado a las copias de seguridad en el nodo `pve-alfonso`, primero se creó el directorio `/var/lib/pi-backups` desde la consola mediante el comando `mkdir -p`. A continuación, se ejecutaron `findmnt -T` y `df -h` sobre dicha ruta para confirmar que no pertenecía a ningún otro recurso previo y verificar su ubicación real, comprobando que la carpeta se aloja dentro del volumen lógico `/dev/mapper/pve-root` (formateado en `ext4` y montado en `/`), el cual cuenta con una capacidad total de `30 GB`, de los cuales `8,7 GB` están ocupados (31 %) y quedan `20 GB` disponibles.

Una vez verificada la ruta, se registró el almacenamiento en la interfaz web de Proxmox VE accediendo a Datacenter → Storage → Add → Directory. Allí se configuró con el identificador `copias-pi` apuntando a `/var/lib/pi-backups`, habilitando únicamente el contenido de tipo `Backup`, restringiendo su disponibilidad exclusivamente al nodo `pve-alfonso` y dejando desmarcada la opción `Shared` al tratarse de un directorio local. Tras guardar los cambios, se volvió a ejecutar `pvesm status` en la consola para comprobar que `copias-pi` aparece operativo (`active`) como almacenamiento de tipo `dir`, mostrando exactamente los mismos valores de capacidad total (`30771108 KiB`), uso (`9038020 KiB`, 29,37 %) y espacio libre (`20144660 KiB`) que el almacenamiento `local`, ya que ambos comparten la misma partición raíz.

Finalmente, se comprobó en el equipo anfitrión que el disco físico dispone de espacio libre suficiente para absorber el crecimiento dinámico del archivo `.vdi` de VirtualBox y evitar bloqueos por falta de espacio real, dado que el espacio disponible que reporta Proxmox internamente no garantiza capacidad física en el anfitrión. Asimismo, queda anotado como consideración de diseño que, al encontrarse tanto el sistema y los discos virtuales (`local` y `local-lvm`) como el destino de respaldos (`copias-pi`) sobre el mismo disco virtual (`/dev/sda`), un fallo o corrupción en dicho disco afectaría simultáneamente al laboratorio completo y a sus copias de seguridad.

**1.4 Ampliación: añade un segundo disco virtual**
Para ampliar la capacidad de almacenamiento del nodo y separar lógicamente las copias de seguridad del disco del sistema, se registró primero la salida inicial del comando `lsblk`, donde únicamente figuraba el disco principal `sda` (de `80,5 GB`) junto con la unidad óptica `sr0`. A continuación, se apagó Proxmox de forma ordenada y, desde la configuración de almacenamiento de la máquina virtual en VirtualBox, se añadió un segundo disco duro virtual nuevo de `20 GiB` manteniendo intacto el disco original de instalación. Tras volver a arrancar el hipervisor y ejecutar de nuevo `lsblk`, se verificó la aparición del nuevo dispositivo de bloque identificado como `sdb` (`20G`), confirmando en la interfaz web dentro de Nodo (`pve-alfonso`) → Disks que `/dev/sdb` figuraba sin uso previo (`Usage: No`).

Una vez contrastado que `/dev/sdb` correspondía exactamente al disco recién incorporado, se accedió a Disks → Directory → Create: Directory para inicializarlo con el sistema de archivos `ext4`, asignándole el identificador `copias-disco` y manteniendo marcada la opción `Add Storage` para que Proxmox lo montase y registrase automáticamente. Posteriormente, en Datacenter → Storage, se editó la entrada generada (cuya ruta de montaje es `/mnt/pve/copias-disco`) para configurar su contenido exclusivamente como `Backup`, restringir su uso al nodo `pve-alfonso` y dejar desmarcada la casilla `Shared`.

Para validar la configuración en consola, se ejecutaron los comandos `lsblk -f`, `findmnt --mountpoint /mnt/pve/copias-disco`, `df -h /mnt/pve/copias-disco` y `pvesm status`. Estos confirmaron que se había creado la partición `/dev/sdb1` formateada en `ext4` (con UUID `c8958927-0e1a-4b60-85b2-ee371d0d6a07`), montada correctamente en `/mnt/pve/copias-disco` con una capacidad real disponible de `19 GB` (`19398208 KiB` libres y apenas `2,1 MB` ocupados por la estructura inicial), y que el almacenamiento `copias-disco` aparecía activo (`active`) en Proxmox. Tras realizar un reinicio limpio del servidor, se repitieron estas mismas comprobaciones verificando la persistencia del montaje automático tras el arranque. Finalmente, cabe destacar como nota de diseño que, aunque esta configuración aísla los discos virtuales dentro de Proxmox, al residir ambos archivos `.vdi` en el mismo disco físico del ordenador anfitrión, el sistema sigue sin estar protegido frente a un fallo físico de dicha unidad en el equipo host.

#### 2. Relaciona las interfaces con tu diseño
Tras revisar la configuración en la interfaz web del nodo (`pve-alfonso`) dentro de **System > Network** y validar los parámetros mediante los comandos `ip -br addr` e `ip route` en la consola, se confirma que el direccionamiento coincide con el diseño planteado en VirtualBox. Por un lado, el puente `vmbr0` está vinculado a la interfaz `nic0` (`enx08002736e8a6`), que corresponde al adaptador **Red NAT** de VirtualBox; este puente tiene asignada la dirección `10.0.2.15/24` y actúa como puerta de enlace predeterminada (`default via 10.0.2.1`) para proporcionar salida a Internet al nodo. Por otro lado, el puente `vmbr1` está asociado a `nic1` (`enx080027a0f47f`), conectada al Adaptador solo-anfitrión (Host-Only), y cuenta con la dirección `192.168.56.10/24` sin puerta de enlace adicional, quedando dedicada exclusivamente a la gestión web desde el equipo anfitrión y a la red interna de las máquinas virtuales.

Adicionalmente, al ejecutar `apt update` desde la terminal para verificar la resolución de nombres mediante el servidor DNS `10.0.2.3` y la conectividad exterior, se comprueba que el nodo resuelve dominios y descarga paquetes correctamente desde los repositorios oficiales de Debian (`deb.debian.org` y `security.debian.org`).

#### 3. Revisión de quién puede administrar el nodo

En Proxmox VE, el control de acceso se gestiona mediante la combinación de **usuarios** (identidades autenticadas mediante reinos como `pam` o `pve`), roles (conjuntos de privilegios predefinidos o personalizados, como `Administrator` o `PVEVMUser`) y **ámbitos o rutas** (objetos del árbol de recursos sobre los que se aplican dichos permisos, como `/` para todo el sistema, `/nodes` o `/storage`, con opción de propagación heredada hacia elementos hijos).

Tras revisar la sección Datacenter > Permissions > Users en el panel web, se comprueba que actualmente el laboratorio únicamente dispone de la cuenta `root@pam` habilitada, sin existir usuarios adicionales ni grupos creados. Al verificar el apartado Permissions, esta cuenta conserva el rol de Administración completa asignado sobre la ruta raíz (`/`), lo que implica que no es una cuenta limitada, sino que tiene privilegios totales sobre toda la instalación de Proxmox y sus recursos. Las cuentas internas de las futuras máquinas virtuales o contenedores se documentarán posteriormente al crearlos, ya que son independientes de los usuarios del panel de administración.

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesitas |
| :--- | :--- | :--- | :--- | :--- |
| `root@pam` | Panel de Proxmox | Administración completa (`Administrator`) | Instalación de Proxmox (`/`) | Preparación, configuración inicial y recuperación del nodo |
| `alumno-lectura@pve` | Panel de Proxmox (y consultas API de prueba) | Solo lectura del nodo mediante el rol `AulaLectura` (`Sys.Audit`, retirado tras la comprobación) | `/nodes/pve-alfonso` (sin propagación) | Comprobar el funcionamiento del control de acceso basado en roles (RBAC) y auditar el estado del nodo sin privilegios de modificación |

Para comprobar el funcionamiento del control de acceso basado en roles y rutas en Proxmox VE, primero se creó desde la sesión administrativa el usuario de prueba `alumno-lectura` dentro del reino de autenticación interno (`pve`), dejándolo habilitado pero sin grupos ni permisos iniciales. Al iniciar sesión con `alumno-lectura@pve` en una ventana privada del navegador, el sistema permitió la autenticación mostrando el usuario en la esquina superior derecha, pero restringió la visualización de recursos: aunque el nodo `pve-alfonso` aparecía en el árbol izquierdo, sus secciones de estado y resumen estaban completamente ocultas y los botones de acción como consola, reinicio o apagado permanecían deshabilitados.

A continuación, se creó el rol personalizado `AulaLectura` asignándole exclusivamente el privilegio de lectura `Sys.Audit`, y se vinculó mediante una ACL a la cuenta `alumno-lectura@pve` sobre la ruta específica `/nodes/pve-alfonso` sin marcar la propagación. Tras volver a iniciar sesión en la ventana privada, el usuario pudo acceder al apartado Summary del nodo y visualizar métricas de CPU, memoria y tiempo de actividad, manteniendo deshabilitadas las acciones de control. Posteriormente, se verificó el alcance real mediante consultas directas a la API REST en el navegador: la petición a `/api2/json/nodes/pve-alfonso/status` devolvió correctamente el objeto JSON con los datos del sistema (`uptime`, `cpu`, `memory`), mientras que la consulta a `/syslog?limit=1` fue bloqueada con un error de permisos (`Permission check failed`, HTTP 403) al requerir el privilegio `Sys.Syslog` no incluido en el rol. Finalmente, tras eliminar la asignación de permiso desde la cuenta `root@pam` y recargar la pestaña de `status`, la API pasó a denegar también esa lectura por falta de `Sys.Audit`, demostrando que la cuenta sigue existiendo pero queda sin autorización sobre el nodo.

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
| :--- | :--- | :--- | :--- |
| `alumno-lectura@pve`, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Permitido sin visibilidad de estado. El usuario accede al panel (`alumno-lectura@pve`), pero en el nodo `pve-alfonso` no aparece el apartado Summary ni métricas del sistema, y los botones de control (Shell, Reboot, Shutdown) están desactivados. |
| Con `AulaLectura` en el nodo | Consultar `status` | Permitido | Permitido. En la interfaz web se habilita la pestaña Summary del nodo y la petición a `.../nodes/pve-alfonso/status` devuelve el JSON completo con `pveversion`, `uptime`, `cpuinfo` y `memory`. |
| Con `AulaLectura` en el nodo | Consultar `syslog` | Denegado, HTTP 403 | Denegado. La API rechaza la solicitud devolviendo `data: null` y el mensaje `"Permission check failed (/nodes/pve-alfonso, Sys.Syslog)"` (nota: en la primera prueba se lanzó contra `pve-apellido`, pero al requerir `Sys.Syslog` —privilegio ausente en `AulaLectura`— el sistema bloquea igualmente la lectura del registro). |
| Tras retirar la asignación | Consultar `status` | Denegado, HTTP 403 | Denegado. Al eliminar la regla en Datacenter > Permissions y recargar `.../nodes/pve-alfonso/status`, la API devuelve `data: null` con el error `"Permission check failed (/nodes/pve-alfonso, Sys.Audit)"`, confirmando la revocación inmediata del acceso. |

#### 4. Ajusta el reparto de recursos

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | Comparte las 2 vCPU de la VM | 2 GiB | Sistema en `local` (`pve-root`, 30 GB) y swap de 7,5 GB | 2 GiB es la RAM recomendada para el SO y los servicios. Los 30 GB bastan para el sistema, las ISOs y las plantillas de contenedor |
| srv-aso | 2 vCPU (límite) | 2 GiB | 10 GB en `local-lvm` | Servidor del servicio ASO sin entorno gráfico, dentro de los recursos orientativos (1-2 vCPU, 1-2 GB) |
| cli-linux | 1 vCPU | 1 GiB | 8 GB en `local-lvm` | Cliente ligero de pruebas, dentro de lo orientativo (1 vCPU, 512 MB-1 GB) |
| Plantillas, ISO, copias y margen | No aplica | 3 GiB de margen | Plantilla ~5 GB en `local-lvm`. ISOs y plantillas CT en `local`. Copias en `copias-disco` (19 GB libres). Margen de `local-lvm`: ~7 GiB | La plantilla apagada no consume RAM. Las copias van a un disco aparte del sistema y de los discos de las máquinas |

## Comandos usados

### Fase 3. Instalacion de Proxmox

```bash
ip -br link
ip -br addr
ip route
pveversion
df -h

nano /etc/network/interfaces
ifreload -a

nano /etc/hosts
hostname -f

reboot
```

### Fase 4. Configuración base del nodo

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
df -h
pvs
vgs
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent

ip route replace default via 10.0.2.1 dev vmbr0
nano /etc/network/interfaces

mkdir -p /var/lib/pi-backups
findmnt -T /var/lib/pi-backups
df -h /var/lib/pi-backups
pvesm status
df -h #en anfitrion
lsblk
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status

ip -br addr
ip route
apt update
```

## Evidencias

### Fase 3. Instalacion de Proxmox


#### Recursos y Red:

![Procesador](/evidencias/capturas-o-salidas/s03-Procesador.png)

![CPU](/evidencias/capturas-o-salidas/s03_CPU.png)

![Almacenamiento](/evidencias/capturas-o-salidas/s03-Almacenamiento.png)

![Disco](/evidencias/capturas-o-salidas/s03-Disco.png)

![RAM](/evidencias/capturas-o-salidas/s03-RAM.png)

![Adaptadores](/evidencias/capturas-o-salidas/s03-Adaptadores.png)

![Interfaces](/evidencias/capturas-o-salidas/s04-interfaces.png)

#### Salida de: hostnamectl, ip -br addr, pveversion, df -h

![Panel proxmox](/evidencias/capturas-o-salidas/s03-hostnamectl.png)

![ip -br addr](/evidencias/capturas-o-salidas/s03-ip_addr.png)

![pveversion](/evidencias/capturas-o-salidas/s03-pveversion.png)

![df -h](/evidencias/capturas-o-salidas/s03-df.png)

#### Panel de Proxmox:

![Panel proxmox](/evidencias/capturas-o-salidas/s03-Panel_proxmox.png)


### Fase 4. Configuracion base del nodo

#### Almacenamiento

![disk](/evidencias/capturas-o-salidas/s04-Disk.png)

![storage](/evidencias/capturas-o-salidas/s04-storage.png)

![lsblk](/evidencias/capturas-o-salidas/s04-lsblk.png)

![findmnt](/evidencias/capturas-o-salidas/s04-findmnt.png)

![pvesm](/evidencias/capturas-o-salidas/s04-pvesmstatus.png)

![df-h](/evidencias/capturas-o-salidas/s04-df-h.png)

![ISO](/evidencias/capturas-o-salidas/s04-ISO.png)

#### Destino de las copias

![backups](/evidencias/capturas-o-salidas/s04-backup.png)

![add backup](/evidencias/capturas-o-salidas/s04-addbackup.png)

![pvesm backup](/evidencias/capturas-o-salidas/s04-pvesmbackup.png)

![df anfitrion](/evidencias/capturas-o-salidas/s04-dfanfitrion.png)

#### Ampliación: añade un segundo disco virtual
![lsblk antes de apagar maquina](/evidencias/capturas-o-salidas/s04-lsblkpre.png)

![segundo disco](/evidencias/capturas-o-salidas/s04-segundodisco.png)

![lsblk despues de encender maquina](/evidencias/capturas-o-salidas/s04-lsblkpost.png)

![disco no usado](/evidencias/capturas-o-salidas/s04-discoañadido.png)

![directorio](/evidencias/capturas-o-salidas/s04-directorio.png)

![directorio editado para backup](/evidencias/capturas-o-salidas/s04-directorioeditado.png)

![comprobaciones antes de reiniciar proxmox](/evidencias/capturas-o-salidas/s04-comprobacionesprereinicio.png)

![comprobaciones despues de reiniciar proxmox](/evidencias/capturas-o-salidas/s04-comprobacionespostreinicio.png)

#### Relaciona las interfaces con tu diseño
![interfaces](/evidencias/capturas-o-salidas/s04-network.png)

![comprobacion de interfaces](/evidencias/capturas-o-salidas/s04-interfacescomandos.png)

![update](/evidencias/capturas-o-salidas/s04-update.png)

#### Revisar quién puede administrar el nodo y creacion de usuarios y permisos
![usuarios](/evidencias/capturas-o-salidas/s04-root.png)

![alumno](/evidencias/capturas-o-salidas/s04-alumno.png)

![acceso con alumno sin permisos](/evidencias/capturas-o-salidas/s04-alumnosinpermisos.png)

![crear rol](/evidencias/capturas-o-salidas/s04-rol.png)

![añadir rol](/evidencias/capturas-o-salidas/s04-rolañadido.png)

![acceso con alumno con permisos](/evidencias/capturas-o-salidas/s04-accesoconpermisos.png)

![ruta de status](/evidencias/capturas-o-salidas/s04-status.png)

![ruta de syslog](/evidencias/capturas-o-salidas/s04-syslog.png)

![permiso retirado](/evidencias/capturas-o-salidas/s04-rutapermisoborrada.png)

![ruta de status muestra error de permisos](/evidencias/capturas-o-salidas/s04-statuserror.png)


## Incidencias

He tenido un error en mi Proxmox porque no tenia acceso a internet debido a que el gateway estaba configurado para la ip 10.0.2.2 en vmbr0, he cambiado la gateway a la 10.0.2.1 y ya tiene acceso a internet. Para cambiarlo he ejecutado ip route replace default via 10.0.2.1 dev vmbr0 para establecer la ruta getaway por defecto, y he cambiado el archivo de configuracion de interfaces de red mediante nano /etc/network/interfaces.

## Conclusion

## Conclusión

El nodo Proxmox VE (`pve-alfonso`) queda instalado, accesible vía web y con salida a Internet tras corregir la puerta de enlace en `vmbr0` (`10.0.2.1`). Se ha verificado la separación lógica entre el almacenamiento del sistema (`local`), el thin-pool para máquinas virtuales (`local-lvm`) y el disco dedicado a copias de seguridad (`copias-disco`), además de comprobar el control de permisos mediante roles. Con el reparto de CPU, RAM y disco definido, el laboratorio está listo para el despliegue de las máquinas virtuales.


[Volver al indice](../README.md)
