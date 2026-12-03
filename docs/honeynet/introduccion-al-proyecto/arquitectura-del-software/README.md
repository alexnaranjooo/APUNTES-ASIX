---
cover: ../../../.gitbook/assets/14-Arquitectura-del-software.png
coverY: 0
---

# 💽 Arquitectura del software

## <mark style="color:$warning;">**Objetivo de esta sección**</mark>

Recoge la planificación y el diseño de la arquitectura de HoneyNet: una calendarización detallada con los objetivos, los resultados a alcanzar y los requisitos técnicos, tanto de hardware como de software.

***

## <mark style="color:$warning;">**El porqué del diseño y la arquitectura**</mark>

Antes de instalar nada, conviene tener un plano de lo que se va a construir. En HoneyNet esto es especialmente importante porque el proyecto reúne virtualización, red segmentada, servicios, seguridad y una aplicación web que depende de todo lo anterior.

* **Mitigar riesgos**: decidir con antelación qué servidor puede hablar con cuál evita errores de seguridad, como que la base de datos sea accesible desde fuera.
* **Escalabilidad y mantenimiento**: separar web, base de datos y copias en contenedores distintos permite actualizar o sustituir una pieza sin tocar las demás. El DNS y el DHCP los da el propio firewall, lo que ahorra una máquina.
* **Optimizar recursos**: el laboratorio corre sobre dos PCs con Proxmox, con solo 8 GB de RAM cada uno; saber cuánta CPU, RAM y disco necesita cada máquina evita quedarse sin recursos a mitad de proyecto.
* **Trabajo en equipo**: con dos personas, los diagramas y las tablas de requisitos hacen que ambos entendamos el mismo objetivo y nos repartamos las tareas.

***

## <mark style="color:$warning;">**Resumen de la arquitectura**</mark>

La arquitectura es **cliente-servidor**. Un cliente en la VLAN de Usuarios obtiene su IP por DHCP y resuelve el dominio con el DNS, ambos de pfSense, y accede por navegador a la web, que consulta la base de datos. El administrador ve en la misma web los paneles de Grafana, a través de un proxy. Todo el tráfico entre VLANs pasa por pfSense.

```mermaid
flowchart LR
    CL["Cliente (VM Debian)<br/>navegador · VLAN 40"]
    PF{{"pfSense (VM)<br/>firewall · router · NAT · DNS · DHCP"}}
    WEB["ct-web<br/>nginx + PHP-FPM · VLAN 60"]
    DB[("ct-db<br/>MariaDB · VLAN 20")]
    BK["ct-backup<br/>rsync + cron · VLAN 20"]
    GF["Grafana<br/>VM SIEM · VLAN 30"]

    CL -- "DHCP, DNS y web" --> PF
    PF --> WEB
    WEB -- "SQL 3306" --> PF
    PF --> DB
    WEB -- "proxy 3000" --> PF
    PF --> GF
    BK -- "rsync por SSH" --> DB
```

***

## <mark style="color:$warning;">**Índice**</mark>

1. [Planificación y funcionalidades](1.-planificacion-y-funcionalidades.md)
2. [Arquitectura del sistema](2.-arquitectura-del-sistema.md)
3. [Diagrama de la base de datos](3.-diagrama-de-la-base-de-datos.md)
4. [Desarrollo y diseño UI/UX](4.-desarrollo-y-diseno-ui-ux.md)
5. [Infraestructura y red (Proxmox)](5.-infraestructura-y-red-proxmox.md)
6. [Seguridad](6.-seguridad.md)
