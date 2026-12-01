# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Anade una entrada al final
de cada sesion y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias utiles; evita frases generales como "he trabajado en Proxmox".

## Sesion 01 - 06/10/26

- Objetivo: iniciar GitHub y la documentacion Markdown.
- Acciones realizadas: PENDIENTE: configuraciones, cambios o investigacion.
- Decisiones y motivos: PENDIENTE: eleccion realizada y alternativas valoradas.
- Pruebas y resultados: PENDIENTE: resultado esperado, comando o metodo y resultado obtenido.
- Documentos o evidencias: [Ficha inicial](00-ficha-inicial.md).
- Incidencias y solucion o estado pendiente: PENDIENTE.
- Siguiente paso: PENDIENTE: accion concreta para la proxima sesion.

Anadir una entrada con esta estructura en cada sesion. El historial de
GitHub registra los commits; no hace falta incluir el hash del propio
commit dentro de su entrada de bitacora.

## Sesion 02 - 13/10/26

- Objetivo: Investigacion de los componentes fisicos y analisis de viabilidad.
- Acciones realizadas: inventario del equipo con el Linux actual (CPU, RAM, disco, red y placa); completada la ficha inicial; redactadas las tres preguntas de viabilidad en 01-inventario-hardware.md; contrastados los requisitos oficiales de Proxmox VE, la ficha de la CPU y la de la placa.
- Decisiones y motivos: modalidad fisica; evitar ZFS por el consumo de RAM de su cache; usar LXC cuando proceda; dictamen provisional "apto con condiciones".
- Pruebas y resultados: comprobar que se cumplan los requisitos minimos. Metodo: comandos del informe de hardware. Resultados: CPU de 64 bits con VT-x, ~7,6 GiB de RAM, SSD de 447,1 GB y NIC Gigabit; saldo calculado de ~2,1 GiB de RAM y ~172 GiB de disco tras el reparto previsto.
- Documentos o evidencias: [Inventario hardware](01-inventario-hardware.md).
- Incidencias y solucion o estado pendiente: eth0 aparece inactiva (comprobar cable y DHCP); modelo exacto y salud del SSD sin comprobar; fichas de Intel y ASUS pendientes de verificar en las webs de los fabricantes.
- Siguiente paso: Diseño de red.


## Sesion 03 - 20/10/26

- Objetivo: Diseño de la estructura de red para Proxmox.
- Acciones realizadas: Creacion de la estructura de red que configurare al crear el Proxmox. He modificado los archivos README.md y 02-diagrama-red.md.
- Decisiones y motivos: Modalidad virtual para simplificar el proceso de montar el Proxmox. Las ips definidas en la estructura de red han sido elegidas teniendo como referencia los enunciados y apuntes del temario.
- Pruebas y resultados: No han habido en esta sesion
- Documentos o evidencias: [Diagrama de red](02-diagrama-red.md).
- Incidencias y solucion o estado pendiente: No han habido en esta sesion
- Siguiente paso: Instalacion de Proxmox


# Sesion 04 - 27/10/26

- Objetivo: Instalacion de Proxmox.
- Acciones realizadas: Instalado el proxmox y configurado sus recursos y su estructura de red.
- Decisiones y motivos: He configurado los recursos del Proxmox teniendo en cuenta lo recomendado en la pagina oficial,y la estructura de red la he hecho a partir del diagrama de red creado en la fase 2.
- Pruebas y resultados: He comprobado que Proxmox funcione buscando la ip configurada del nodo en el buscador de google.com y se ha abierto el Panel de Proxmox con todo lo que he configurado.
- Documentos o evidencias: [Instalacion de Proxmox](03-instalacion-proxmox.md).
- Incidencias y solucion o estado pendiente: Nulas.
- Siguiente paso: Configuracion base del nodo.


## Sesiones 05,06,07,08,09 - (3/11/26 - 01/12/26)

- Objetivo: Configuración base del nodo
- Acciones realizadas:
  - Identifiqué el almacenamiento del nodo (`sda` de 80,5 GB con LVM: `pve-root`, `pve-swap` y thin pool `pve-data`) y lo relacioné con `local` y `local-lvm`.
  - Creé `copias-pi` y añadí un segundo disco de 20 GiB como `copias-disco` para las copias.
  - Comprobé la red (`vmbr0` 10.0.2.15/24 y `vmbr1` 192.168.56.10/24) y ejecuté `apt update`.
  - Probé el acceso limitado con `alumno-lectura@pve` y el rol `AulaLectura`, y actualicé la tabla de recursos.
- Decisiones y motivos:
  - Los discos de las máquinas irán en `local-lvm` y las ISOs en `local`, porque un pool thin no guarda archivos ISO.
  - Reduje los discos de `srv-aso` (10 GB) y `cli-linux` (8 GB) para que quepan en el thin pool con margen.
  - Las copias van separadas del disco del sistema, en `copias-disco`.
- Pruebas y resultados:
  - `pvesm status`, `df -h` y `lsblk` coinciden con el panel.
  - `copias-disco` sigue montado tras reiniciar, con 19 GB libres.
  - `apt update` resuelve y descarga de Debian.
  - El usuario `alumno-lectura@pve` puede ver `status`, pero `syslog` da 403. Sin permiso, `status` se rechaza.
- Documentos o evidencias: [Instalación y configuración base](03-instalacion-proxmox.md), [Diagrama de red](02-diagrama-red.md).
- Incidencias y solucion o estado pendiente:
  - El gateway de `vmbr0` era `10.0.2.2` y no daba salida. Lo cambié a `10.0.2.1` y lo guardé en `/etc/network/interfaces`.
- Siguiente paso: Crear una base Linux ligera que pueda reutilizar para el servidor y el cliente.


[Volver al indice](../README.md)
