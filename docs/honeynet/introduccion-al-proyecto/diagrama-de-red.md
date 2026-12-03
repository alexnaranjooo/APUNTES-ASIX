---
cover: ../../.gitbook/assets/09-Diagrama-de-red.png
coverY: 0
---

# 🌐 Diagrama de red

### <mark style="color:$warning;">**Introducción**</mark>

Esquema general de la arquitectura de **HoneyNet**: dos PCs con **Proxmox** (el PC 1 con pfSense + Suricata en una VM, honeypots, servidores, web y usuario; el PC 2 con el SIEM y Kali), un switch **HP 1810-24**, seis VLANs internas más la WAN y el flujo de tráfico permitido entre ellas. pfSense da además el DNS y el DHCP de la red. El hardware se detalla en [Infraestructura física](infraestructura-fisica.md) y el direccionamiento en [Infraestructura y red (Proxmox)](arquitectura-del-software/5.-infraestructura-y-red-proxmox.md).

***

### <mark style="color:$warning;">**Esquema general**</mark>

```mermaid
flowchart TB
    INTERNET(("Red del centro<br/>VLAN 99 · WAN"))

    PF{{"pfSense + Suricata (VM en PC 1)<br/>Firewall / Router / IDS / DNS / DHCP"}}

    subgraph ATK["VLAN 50 — Atacante (PC 2)"]
        KALI["Kali Linux<br/>(solo en pruebas)"]
    end

    subgraph DMZ["VLAN 10 — DMZ (PC 1)"]
        COWRIE["Cowrie<br/>SSH / Telnet"]
        DIONAEA["Dionaea<br/>SMB / FTP / MySQL"]
        DVWA["DVWA<br/>Web vulnerable"]
    end

    subgraph SRV["VLAN 20 — Servidores (PC 1)"]
        MYSQL[("ct-db<br/>MariaDB de la web")]
        BACKUP["ct-backup<br/>rsync + cron"]
    end

    subgraph MGMT["VLAN 30 — Gestión (PC 2)"]
        WAZUH["Wazuh completo (SIEM)"]
        GRAFANA["Grafana"]
    end

    subgraph USERS["VLAN 40 — Usuarios (PC 1)"]
        CLIENT["VM cliente simulado"]
    end

    subgraph WEB["VLAN 60 — Web (PC 1)"]
        NGINX["ct-web<br/>nginx + PHP-FPM"]
    end

    ADMIN(("Administrador"))

    INTERNET --- PF
    KALI -- "ataques" --> PF
    PF -- "tráfico permitido" --> DMZ
    PF <--> SRV
    PF <--> MGMT
    PF <--> USERS
    PF <--> WEB

    USERS -- "80 / 443" --> WEB
    WEB -- "3306" --> SRV
    WEB -- "Grafana 3000" --> MGMT
    ADMIN -- "único acceso directo" --> MGMT

    DMZ -. "logs 1514/1515" .-> MGMT
    SRV -. "logs" .-> MGMT
    WEB -. "logs" .-> MGMT
```

***

### <mark style="color:$warning;">**Reglas de tráfico**</mark>

| Origen                     | Destino                         | ¿Permitido?                                | Motivo                                                                                                     |
| -------------------------- | ------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Atacante (Kali, VLAN 50)   | DMZ, vía pfSense                | ✅ Sí                                       | Es el tráfico que el proyecto busca atraer y capturar                                                      |
| Atacante                   | Web                             | ✅ Solo 80 y 443                            | Probar el sitio de la empresa                                                                              |
| Atacante                   | Servidores / Gestión / Usuarios | ❌ No                                       | pfSense nunca expone directamente las VLANs internas                                                       |
| DMZ                        | Gestión                         | ✅ Solo logs (1514/1515, un sentido)        | Monitorización, no es tráfico de ataque                                                                    |
| DMZ                        | Resto de VLANs                  | ❌ No                                       | Si un honeypot se compromete, debe quedar aislado. No necesita base de datos: los ataques los guarda Wazuh |
| Servidores                 | Gestión                         | ✅ Solo logs                                | Igual que el caso anterior                                                                                 |
| Servidores, Usuarios y Web | pfSense                         | ✅ Solo DNS (y DHCP en la VLAN de Usuarios) | pfSense da el DNS y el DHCP; el resto de su administración está bloqueada                                  |
| Web                        | Servidores                      | ✅ Solo `ct-db` (3306)                      | La web consulta su base de datos                                                                           |
| Web                        | Gestión                         | ✅ Grafana (3000) y logs (1514/1515)        | Proxy de `/grafana/` para el panel de administración y agente de logs                                      |
| Usuarios                   | Web                             | ✅ Solo 80 y 443                            | Visitar la web de la empresa                                                                               |
| Usuarios                   | DMZ / Gestión / Servidores      | ❌ No                                       | Los empleados simulados no tienen motivo para tocar esas VLANs                                             |
| Red del centro (WAN)       | Web                             | ✅ Solo 80, por reenvío de puertos          | La web se publica a través de pfSense, solo para las redes del centro                                      |
| Administrador              | Gestión                         | ✅ Único acceso directo                     | Es la VLAN más protegida de todas                                                                          |

El detalle de las reglas de pfSense y de UFW está en [Seguridad](arquitectura-del-software/6.-seguridad.md).
