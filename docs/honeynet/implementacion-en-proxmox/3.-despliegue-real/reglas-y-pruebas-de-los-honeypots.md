---
description: >-
  Reglas de pfSense para la DMZ y la VLAN del atacante, Suricata en la DMZ,
  pruebas contra los honeypots, limitaciones y problemas encontrados.
---

# Reglas y pruebas de los honeypots

Continuación de la página Honeypots en la DMZ.

## **8.&#x20;**<mark style="color:$warning;">**Reglas de pfSense para la DMZ**</mark>

**Concepto:** hay que dejar que **entren** los ataques, y solo a lo que es señuelo, manteniendo que la DMZ **nunca inicie** conexiones. pfSense recuerda el estado de cada conexión, así que la respuesta de un honeypot a quien le habla vuelve sola y la DMZ no necesita ninguna regla de salida.

Se crea el alias de puertos `PUERTOS_HONEYPOTS` (21, 445, 1433, 2222, 2223, 3306 y 8080) y estas reglas:

| Interfaz | Acción                                   | Origen            | Destino      | Puertos             | Descripción                          |
| -------- | ---------------------------------------- | ----------------- | ------------ | ------------------- | ------------------------------------ |
| OPT4ATK  | Pass, TCP                                | `OPT4ATK subnets` | `10.0.10.10` | `PUERTOS_HONEYPOTS` | `ATK a honeypots (solo sus puertos)` |
| OPT1DMZ  | Block, cualquier protocolo, con registro | cualquiera        | cualquiera   | n/a                 | `Bloquear todo lo que inicie la DMZ` |

La regla de OPT4ATK es la única forma de llegar a los honeypots. Cuando exista Wazuh se añadirá encima de la regla de bloqueo de la DMZ un permiso para enviar los registros por los puertos 1514 y 1515. Se comprueba desde `vm-honeypots` que no llega a ninguna red interna:

```bash
ping -c 2 10.0.20.11
ping -c 2 10.0.40.10
ping -c 2 10.0.30.1
```

Los tres pierden el 100 % de los paquetes, y en _Status → System Logs → Firewall_ aparecen los bloqueos con origen `10.0.10.10`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `09-reglas-dmz-atk`: las reglas de OPT1DMZ y de OPT4ATK y los tres `ping` fallando.
{% endhint %}

## **9.&#x20;**<mark style="color:$warning;">**Suricata en la DMZ**</mark>

Suricata se añade como segunda interfaz, `OPT1DMZ`, en modo solo avisar y con `Block Offenders` **desactivado**: si bloqueara las IP de los atacantes, expulsaría a quienes interesa que interactúen con los honeypots. Con las dos interfaces, pfSense usa el 31 % de su memoria y el 2 % de CPU. El detalle está en la página de Suricata (IDS).

{% hint style="info" %}
**CAPTURA PENDIENTE** — `10-suricata-interfaces`: la lista de interfaces con WEB y DMZ en marcha y el Dashboard de pfSense con la memoria.
{% endhint %}

## **10.&#x20;**<mark style="color:$warning;">**Pruebas contra los honeypots**</mark>

Como Kali aún no existe (irá en el PC 2), las pruebas se hacen desde `vm-cliente` con una regla **temporal** en OPT3USERS, la primera de la lista, que deja pasar solo desde `10.0.40.10` hacia `10.0.10.10` y a los puertos de `PUERTOS_HONEYPOTS`. La regla se borra al terminar.

En `vm-cliente` hace falta `nmap`, que no viene instalado ni se puede instalar con el usuario normal (no tiene `sudo`), así que estos comandos se lanzan como `root`:

```bash
ssh -p 2222 root@10.0.10.10
curl -sI http://10.0.10.10:8080
nmap -Pn -sV -p 21,445,1433,2222,2223,3306,8080 10.0.10.10
```

Con `ssh`, Cowrie acepta una contraseña cualquiera y responde a los comandos de reconocimiento como un Debian falso (se prueba `uname -a` y `whoami`). El escaneo necesita `-Pn` porque el firewall no deja pasar los pings con los que se comprueba si el equipo está vivo. Identifica los servicios:

| Puerto | Estado | Lo que detecta el escaneo                                          |
| ------ | ------ | ------------------------------------------------------------------ |
| 21     | open   | `Synology DiskStation NAS ftpd` (Dionaea se hace pasar por un NAS) |
| 445    | open   | `Dionaea honeypot smbd`                                            |
| 1433   | open   | `Dionaea honeypot MS-SQL server`                                   |
| 2222   | open   | `OpenSSH 9.2p1 Debian` (Cowrie)                                    |
| 2223   | open   | `Cowrie honeypot telnetd`                                          |
| 3306   | open   | `MySQL 5.7.16` (Dionaea)                                           |
| 8080   | open   | `Apache httpd 2.4.25` (DVWA)                                       |

{% hint style="info" %}
**CAPTURA PENDIENTE** — `11-cowrie-ssh`: la sesión SSH desde `vm-cliente` a Cowrie.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `12-escaneo`: la salida del escaneo con los siete puertos.
{% endhint %}

**Qué queda registrado.** Un mismo ataque aparece en tres sitios:

* **Cowrie:** `cowrie.json` guarda la sesión y los comandos, con la **IP real del atacante** (`10.0.40.10`, 55 entradas), y no la de Docker. Las entradas con `172.20.0.1` son las de la prueba hecha desde dentro de la VM, que sí pasa por la red de Docker.
* **Dionaea:** `dionaea.log` y `dionaea.sqlite` (unos 364 KB tras el escaneo) registran las conexiones.
* **Suricata:** en _Services → Suricata → Alerts_, con la interfaz DMZ, aparecen `ET SCAN Possible Nmap User-Agent Observed` (de `10.0.40.10` a `10.0.10.10:8080`) y `SURICATA Applayer Detect protocol only one direction` en el 2223.

En `vm-honeypots`, desde `/opt/honeypots`:

```bash
grep -o '"src_ip":"[^"]*"' data/cowrie/log/cowrie.json | sort | uniq -c
ls -la data/dionaea/log data/dionaea/lib
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `13-logs-honeypots`: el recuento de IP en `cowrie.json` y el listado de las carpetas de Dionaea.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `14-suricata-alertas`: las alertas de Suricata en la interfaz DMZ.
{% endhint %}

Por último se borra la regla temporal de OPT3USERS, que vuelve a tener sus cinco reglas, y se comprueba desde `vm-cliente` que ya no se llega a la DMZ:

```bash
curl -m 5 -sI http://10.0.10.10:8080
```

La petición se corta por tiempo de espera sin respuesta.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `15-regla-temporal-borrada`: OPT3USERS sin la regla temporal y la petición sin respuesta.
{% endhint %}

## <mark style="color:$warning;">**Limitaciones y pendientes**</mark>

* **Permisos de las carpetas:** el permiso 777 es provisional. Cowrie escribe como el usuario 999 y Dionaea como el 1000, así que se cambiará por permisos ajustados a cada uno.
* **Cowrie es reconocible:** el escaneo identifica su Telnet como `Cowrie honeypot telnetd`. Un atacante con las mismas herramientas podría detectar que es un señuelo. Se revisará en la Fase 7, cuando haya tráfico real.
* **Imágenes antiguas:** las de Dionaea y DVWA tienen 6 años. Para una web vulnerable a propósito es lo esperado, pero conviene dejarlo dicho en la memoria.
* **Kali:** las pruebas se hicieron desde `vm-cliente`. Se repetirán desde Kali cuando esté el PC 2 (Fase 5).
* **Registros hacia Wazuh:** falta la regla de la DMZ para enviarlos por los puertos 1514 y 1515, que se añadirá en la Fase 5.
* **Memoria:** 1 GiB para tres contenedores va justo, con unos 414 MiB disponibles tras el arranque. Conviene revisarlo con `docker stats` cuando haya tráfico real.

## <mark style="color:$warning;">**Problemas encontrados**</mark>

| Problema                                                                 | Causa                                                                                                                                     | Solución                                                                                                         |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ip route` sin `default via 10.0.10.1` y con una dirección `169.254.x.x` | En el fichero de interfaces quedó el bloque DHCP original debajo del bloque de IP fija, y el cliente DHCP seguía vivo                     | Dejar un solo bloque para la tarjeta, sin `allow-hotplug` ni `inet dhcp`, y reiniciar la VM                      |
| `apt update` falla con «Fallo temporal al resolver»                      | `dhcpcd` regenera `resolv.conf` al arrancar y borra el DNS puesto a mano                                                                  | Poner el DNS también en `resolv.conf.head`                                                                       |
| El `docker-compose.yml` escrito a mano tenía errores                     | Erratas en `image` y `environment`, la etiqueta `latest` mal escrita, un servicio sin escribir y sangrías incorrectas                     | `docker compose config -q` detecta los errores de sintaxis y `--services` comprueba que salen los tres servicios |
| `docker compose` dice `no configuration file provided`                   | Se ejecutó fuera de `/opt/honeypots`                                                                                                      | Entrar en esa carpeta antes de lanzar cualquier comando de Compose                                               |
| El FTP de Dionaea sale `closed` y no registra conexiones                 | Faltaban las carpetas `ftp/root` y `tftp/root` y Dionaea no podía abrir su base de datos, porque solo se montaba la subcarpeta `binaries` | Montar todo `var/lib/dionaea` desde la VM, con las subcarpetas creadas                                           |
| El escaneo dice `Host seems down`                                        | El firewall no deja pasar los pings con los que se comprueba si el equipo existe                                                          | Añadir `-Pn`                                                                                                     |
