---
cover: ../../.gitbook/assets/08-Alcance-y-limitaciones.png
coverY: 0
---

# ✂️ Alcance y limitaciones

## <mark style="color:$warning;">**Introducción**</mark>

Delimita con claridad **qué incluye** HoneyNet, **qué queda fuera a propósito** y qué factores limitan el proyecto. Dejarlo por escrito evita que una decisión consciente parezca un olvido.

***

## <mark style="color:$warning;">**Dentro del alcance**</mark>

* Infraestructura sobre dos PCs del centro, cada uno con **Proxmox**: el **PC 1** con pfSense + Suricata (en una VM), honeypots, servidores, web y cliente, y el **PC 2** con el SIEM y Kali. Conectados con un switch **HP 1810-24**.
* Segmentación en seis VLANs internas (más la WAN) con **pfSense + Suricata**, que además da el **DNS** y el **DHCP** de la red.
* Servicios internos en contenedores: base de datos MariaDB y copias de seguridad.
* Tres honeypots en Docker: **Cowrie**, **Dionaea** y **DVWA**.
* SIEM con **Wazuh completo** y visualización con **Grafana**.
* Alertas por **Telegram** desde Grafana.
* Exposición **controlada** de honeypots a internet mediante una VPS.
* Acceso remoto al laboratorio con **NetBird** (VPN).
* Parte web del proyecto, alojada en un servidor **nginx** con PHP y MariaDB, con login de administrador y paneles de Grafana incrustados.
* Documentación completa en este GitBook, memoria y defensa.

## <mark style="color:$warning;">**Fuera del alcance**</mark>

* Alta disponibilidad real o clúster: los dos Proxmox son **independientes**, sin clúster.
* Entornos de producción: es un laboratorio de estudio, no una red para proteger una empresa real.
* Análisis forense profundo del malware capturado (se guardan las muestras, pero no se hace ingeniería inversa).
* El firewall físico **Juniper NetScreen-25**, prestado por el centro, queda aparcado.
* **Bloqueo automático de IPs** en pfSense: es un extra opcional si sobra tiempo.
* Un servidor DNS y DHCP propio en un contenedor (Bind9 y Kea): se estudian en clase, pero el proyecto usa los de pfSense para ahorrar memoria.
* Guardar los ataques capturados en la base de datos de la web: los registra Wazuh y los muestra Grafana.
* Atribución de los atacantes: se registran IPs y comportamiento, no se investiga quién hay detrás.

***

## <mark style="color:$warning;">**Limitaciones**</mark>

### <mark style="color:$warning;">**Técnicas**</mark>

* **Poca memoria**: cada PC tiene **8 GB de RAM** y el centro no puede ampliarlos. En disco, el PC 1 tiene un SSD de 128 GB y el PC 2 tiene un disco duro de 500 GB y un SSD de 256 GB. Obliga a usar contenedores ligeros, a limitar la retención de datos de Wazuh y a encender Kali solo durante las pruebas.
* **pfSense en una VM** del PC 1, con una sola tarjeta de red: WAN y redes internas viajan por el mismo cable en trunk, con la VLAN 99 como WAN. Todo el tráfico entre VLANs pasa por un único enlace.
* **pfSense concentra varios servicios** (firewall, DNS y DHCP): si la VM se apaga, la red interna se queda sin ellos. Los servidores llevan IP fija para que sigan funcionando entre ellos.
* **Wazuh completo es la pieza más pesada**: funciona, pero con poco margen de memoria. El plan B es una versión ligera (solo el manager con Loki y Grafana).
* **Hardware prestado**: los PCs, el switch y el firewall son del centro, y podrían reiniciarse o reinstalarse. Las configuraciones se guardan fuera de los equipos.
* **Equipos en un aula cerrada**: no se puede acceder físicamente a los PCs, así que los cambios que puedan cortar la red se hacen con cuidado y se dejan para cuando haya acceso.
* **Sin portátil de administración fijo**: se administra desde un puerto del switch en la VLAN 30.
* **Herramientas nuevas**: Proxmox, Docker, pfSense, Wazuh y Grafana se aprenden durante el proyecto, por lo que cada fase incluye curva de aprendizaje.

### <mark style="color:$warning;">**De equipo y tiempo**</mark>

* Equipo de **dos personas**, sin un especialista dedicado a monitorización.
* Fecha de entrega fija (febrero-marzo), lo que obliga a priorizar.

### <mark style="color:$warning;">**Ambición del proyecto**</mark>

* El **bloqueo automático de IPs** es la parte más ambiciosa. Puede no completarse en esta primera versión; si ocurre, las fases anteriores siguen siendo un proyecto completo y funcional por sí mismas.

***

## <mark style="color:$warning;">**Consideraciones de seguridad**</mark>

* La exposición a internet se hace **solo al final** (Fase 7), desde una VPS y tras revisar y endurecer las reglas.
* La DMZ **nunca puede iniciar conexiones** hacia otras VLANs, salvo el envío de logs a Wazuh, que está documentado.
* Los datos capturados (IPs, sesiones, malware) se tratan como material de estudio dentro del laboratorio.
* Las muestras de malware **no deben ejecutarse** fuera de un entorno aislado.

> El razonamiento detrás de estas reglas está en [Diagrama de red](diagrama-de-red.md), en [Seguridad](arquitectura-del-software/6.-seguridad.md) y en la Fase 0.
