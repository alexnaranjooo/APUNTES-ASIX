---
cover: ../../.gitbook/assets/10-Checklist-estado-del-proyecto.png
coverY: 0
---

# ✔️ Checklist / estado del proyecto

## <mark style="color:$warning;">**Introducción**</mark>

Seguimiento del estado de **HoneyNet** fase a fase. Se actualiza a medida que se avanza: marca cada casilla cuando esté hecha y cambia el estado de la fase en la tabla resumen.

> Las subtareas de cada fase son una propuesta de trabajo basada en el stack del proyecto; ajústalas según vayas descubriendo qué hace falta de verdad en cada paso.

## <mark style="color:$warning;">**Resumen de estado**</mark>

| Fase   | Contenido                                                           | Estado      |
| ------ | ------------------------------------------------------------------- | ----------- |
| **F0** | Profundización: Proxmox, Docker, VLANs de seguridad, stack completo | ✅ Hecha     |
| **F1** | Inventario y Proxmox en los dos PCs                                 | ✅ Hecha     |
| **F2** | VLANs, switch y pfSense (en VM) + Suricata                          | 🟡 En curso |
| **F3** | Servicios internos (MariaDB y copias), DNS y DHCP en pfSense, y web | ✅ Hecha     |
| **F4** | Honeypots: Cowrie, Dionaea, DVWA                                    | ✅ Hecha     |
| **F5** | Wazuh completo (SIEM)                                               | ⚪ Pendiente |
| **F6** | Grafana, alertas por Telegram y paneles en la web                   | ⚪ Pendiente |
| **F7** | Exposición controlada a internet (VPS)                              | ⚪ Pendiente |
| **F8** | Memoria y presentación                                              | ⚪ Pendiente |

### <mark style="color:$warning;">**Fase 0 — Profundización**</mark>

* [x] Bloque 1 — Proxmox (node, VM, LXC, storage, bridge, snapshot, template)
* [x] Bloque 2 — Docker (imagen, contenedor, volumen, Compose, red Docker)
* [x] Bloque 3 — VLANs aplicadas a seguridad (razonamiento de cada VLAN y defensa en profundidad)
* [x] Bloque 4 — Cada servicio del stack (qué hace y por qué está ahí)
* [x] Páginas de la Fase 0 y diagrama de red publicados en el GitBook

### <mark style="color:$warning;">**Fase 1 — Inventario y Proxmox en los dos PCs**</mark>

Lo que se va haciendo se documenta en [Implementación en Proxmox](../implementacion-en-proxmox/).

**PC 1**

* [x] Instalar Proxmox VE en el PC 1 y acceder a la interfaz web (`https://IP-DEL-PC:8006`)
* [x] Inventario del PC 1 (i5-8500, 8 GB de RAM, SSD de 128 GB, una NIC)
* [x] Repositorios gratuitos y actualización del PC 1
* [x] Usuario administrador propio y contraseñas fuertes
* [x] Subir las ISOs de Debian 13, pfSense y Kali y la plantilla de contenedor Debian 13
* [x] Plantilla de VM Debian 13 y prueba de clonado
* [x] Práctica: VM con nginx y contenedor LXC conectados ([Práctica](../implementacion-en-proxmox/2.-pruebas/practica-vm-con-nginx-y-contenedor-lxc.md))
* [x] Snapshots y copia programada, con una copia fuera de los PCs ([Copias de seguridad y snapshots](../implementacion-en-proxmox/1.-plantillas-y-configuracion-basica/copias-de-seguridad-y-snapshots.md))
* [x] Red interna `vmbr1` con VLANs y reenvío de puertos con iptables ([Red interna con VLAN](../implementacion-en-proxmox/2.-pruebas/red-interna-con-vlan-vmbr1.md))

**Acceso y permisos**

* [x] El centro permite instalar Proxmox en el PC 2
* [x] Preguntas al centro resueltas (salida a internet, Kali, NetBird y reinicios)
* [x] Configurar NetBird para trabajar en remoto

**PC 2**

* [x] Inventario del PC 2 (8 GB de RAM, disco duro de 500 GB, SSD de 256 GB y una NIC)
* [x] Instalar Proxmox en el PC 2
* [x] Repositorios gratuitos, actualización y usuario administrador del PC 2

### <mark style="color:$warning;">**Fase 2 — VLANs, switch y pfSense**</mark>

Lo hecho está documentado en [Red real del proyecto](../implementacion-en-proxmox/3.-despliegue-real/red-real-del-proyecto.md).

* [ ] Configurar en el switch HP 1810-24 las VLANs 99, 10, 20, 30, 40, 50 y 60 y los puertos en trunk
* [ ] Pasar `vmbr0` a VLAN-aware en los dos nodos y mover la gestión a la VLAN 30
* [x] Crear la VM de pfSense en el PC 1 (una tarjeta para la WAN y otra con todas las VLANs, arranque automático)
* [x] Definir las VLANs 10, 20, 30, 40, 50 y 60 sobre la tarjeta de pfSense (la WAN va por `vmbr0` hasta tener el switch)
* [x] Desactivar el checksum offload de pfSense
* [x] Escribir las reglas de firewall de las VLANs de servidores, usuarios y web ([Seguridad](arquitectura-del-software/6.-seguridad.md))
* [x] DNS Resolver y DHCP por MAC en pfSense, con la zona `honeynet.lan` (sin contenedor de DNS)
* [x] Reenvío de puertos de la WAN hacia `ct-web`
* [x] Instalar y activar Suricata con reglas ET Open, en la VLAN Web y en la DMZ ([Suricata](../implementacion-en-proxmox/3.-despliegue-real/red-con-pfsense/suricata-ids.md))
* [x] Probar el aislamiento entre VLANs (desde la VLAN de Usuarios)

### <mark style="color:$warning;">**Fase 3 — Servicios internos y web**</mark>

* [x] `ct-db`: MariaDB con el esquema `honeypot_web` y los usuarios `web_app` y `web_admin` con permisos mínimos
* [x] `ct-web`: nginx + PHP-FPM conectado a la base de datos
* [x] Comprobar que la VLAN de Usuarios obtiene IP, resuelve nombres y abre la web
* [x] UFW y SSH con claves en `ct-db` y `ct-web`, y HTTPS en `ct-web`
* [x] `ct-backup`: copias automáticas con rsync + cron ([Copias de seguridad con ct-backup](../implementacion-en-proxmox/3.-despliegue-real/contenedores/copias-de-seguridad-con-ct-backup.md))
* [x] Borrar el contenedor `ct-dns-dhcp`, que ya no se usa

### <mark style="color:$warning;">**Fase 4 — Honeypots**</mark>

Lo hecho está documentado en la página Honeypots en la DMZ, dentro de Despliegue real.

* [x] Instalar Docker en la VM de la DMZ
* [x] Escribir el archivo de Docker Compose con Cowrie, Dionaea y DVWA
* [x] Configurar volúmenes para logs y muestras de malware
* [x] Reglas de pfSense para la DMZ y Suricata en la DMZ
* [x] Atacar los honeypots y comprobar que registran (desde `vm-cliente`; la prueba con Kali se repite en la Fase 5)

### <mark style="color:$warning;">**Fase 5 — Wazuh completo (SIEM)**</mark>

* [ ] Desplegar Wazuh completo en la VLAN de Gestión (PC 2), con las contraseñas por defecto cambiadas
* [ ] Conectar los logs de Cowrie, Dionaea, Suricata y la web
* [ ] Crear reglas de correlación (por ejemplo, fuerza bruta)
* [ ] Fijar una retención corta de datos
* [ ] Verificar que las alertas aparecen al atacar desde Kali

### <mark style="color:$warning;">**Fase 6 — Grafana, alertas y paneles en la web**</mark>

* [ ] Desplegar Grafana y conectarlo a Wazuh
* [ ] Crear dashboards, tabla de logs y mapa de atacantes
* [ ] Configurar alertas por Telegram desde Grafana
* [ ] Incrustar los paneles en `/admin` mediante el proxy de nginx, con la excepción Web → Grafana en pfSense
* [ ] Probar el login de administrador y que `/admin` solo responde desde la red interna
* [ ] _Extra opcional:_ bloqueo automático de IPs en pfSense _(puede no llegar en la primera versión)_

### <mark style="color:$warning;">**Fase 7 — Exposición a internet**</mark>

* [ ] Revisar y endurecer las reglas antes de exponer nada
* [ ] Desplegar los honeypots en la VPS y abrir el túnel VPN desde pfSense
* [ ] Comprar un dominio y ponerlo en Cloudflare
* [ ] Publicar la web con Cloudflare Tunnel y el WAF de Cloudflare, con una regla de salida en pfSense solo para `ct-web` y el puerto 443
* [ ] Leer la IP real de los visitantes de la web desde la cabecera `CF-Connecting-IP` para que los logs sirvan
* [ ] Monitorizar los primeros ataques reales
* [ ] Verificar que ningún atacante alcanza las VLANs internas

{% hint style="info" %}
Los honeypots de SSH, Telnet y el resto de puertos **no van detrás de Cloudflare**: su proxy gratuito solo sirve HTTP y HTTPS, y los honeypots perderían la IP real de los atacantes. Esos puertos se exponen directamente desde la VPS.
{% endhint %}

### <mark style="color:$warning;">**Fase 8 — Memoria y presentación**</mark>

* [ ] Redactar la memoria del proyecto
* [ ] Recopilar capturas, datos y estadísticas de ataques reales
* [ ] Preparar la presentación
* [ ] Ensayar la defensa

### <mark style="color:$warning;">**Parte web**</mark>

Detalle en [Parte web](parte-web/) y en [Arquitectura del software](arquitectura-del-software/).

* [x] Mapa del sitio
* [x] Mockups / wireframes con notas (a partir del mockup de Figma)
* [x] Pruebas por perfil de usuario
* [x] Datos por pantalla
* [x] Webgrafía
* [x] Arquitectura del software documentada (requisitos, sistema, base de datos, UI/UX, infraestructura y seguridad)
* [x] Servidor nginx para alojar la web (en la Fase 3)
* [ ] Login de administrador y panel `/admin` (en la Fase 6)
