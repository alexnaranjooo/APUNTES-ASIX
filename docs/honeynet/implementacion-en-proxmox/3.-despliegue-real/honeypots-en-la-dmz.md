---
description: >-
  VM de honeypots en la DMZ con Docker Compose: Cowrie, Dionaea y DVWA, con
  volúmenes de logs, reglas de pfSense, Suricata y pruebas.
---

# Honeypots en la DMZ

## <mark style="color:$warning;">**Objetivo**</mark>

Una sola VM, `vm-honeypots`, en la **DMZ (VLAN 10)** ejecuta tres honeypots en contenedores Docker. Si un atacante compromete uno, se queda dentro de esa VM: pfSense impide que la DMZ inicie conexiones hacia ninguna otra red, y cada honeypot vive en su propia red Docker para que no puedan hablar entre ellos.

## <mark style="color:$warning;">**Qué se despliega**</mark>

| Honeypot | Imagen                 | Qué simula                                                                                           | Puertos                    | Dónde guarda el registro                                |
| -------- | ---------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------- |
| Cowrie   | `cowrie/cowrie`        | Servidor SSH y Telnet falso (`srv-prod01`) que acepta casi cualquier contraseña y anota cada comando | 2222 (SSH) y 2223 (Telnet) | `data/cowrie/log/cowrie.json`                           |
| Dionaea  | `dinotools/dionaea`    | Servicios de red falsos (FTP, SMB, SQL Server y MySQL) que capturan las conexiones y el malware      | 21, 445, 1433 y 3306       | `data/dionaea/log/` y `data/dionaea/lib/dionaea.sqlite` |
| DVWA     | `vulnerables/web-dvwa` | Aplicación web vulnerable a propósito                                                                | 8080                       | `data/dvwa/log/` (registros de Apache)                  |

Todas las carpetas de datos cuelgan de `/opt/honeypots` en la VM. Cowrie usa el 2222 y el 2223 para no tocar el SSH real de la VM; en la Fase 7, en la VPS, una redirección del 22 al 2222 lo dejará como un SSH normal para los atacantes. Dionaea no usa el 80, así que no choca con DVWA, que va por el 8080.

## **1.&#x20;**<mark style="color:$warning;">**La VM**</mark>

Clon completo de la plantilla `debian13-base` (ID 9000), con una sola tarjeta de red: así todo el tráfico de los honeypots pasa por pfSense y no hay ningún camino que se lo salte.

| Ajuste      | Valor                           |
| ----------- | ------------------------------- |
| ID y nombre | 310, `vm-honeypots`             |
| Memoria     | 1024 MiB                        |
| Disco       | 10 GiB                          |
| Red         | bridge `vmbr1`, VLAN 10, VirtIO |

Como es un clon, hay que darle identidad propia para que no comparta nombre ni claves SSH con la plantilla: se regeneran las claves del servidor (`ssh-keygen -A` y reiniciar `ssh`), se cambia el nombre con `hostnamectl set-hostname vm-honeypots` y se sustituye el nombre antiguo por `vm-honeypots` en el fichero de hosts.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `01-vm-hardware`: el hardware de la VM 310 en Proxmox (memoria, disco y tarjeta con la VLAN 10).
{% endhint %}

## **2.&#x20;**<mark style="color:$warning;">**IP fija**</mark>

La DMZ no tiene servidor DHCP, así que la VM lleva IP fija: `10.0.10.10/24`, con `10.0.10.1` (pfSense) como puerta de enlace. En el fichero de interfaces de red el bloque de la tarjeta (`ens18`) queda así, y es el **único** bloque de esa tarjeta:

```
auto ens18
iface ens18 inet static
        address 10.0.10.10/24
        gateway 10.0.10.1
```

El DNS (`nameserver 1.1.1.1`) se fija también en `resolv.conf.head`, porque el cliente DHCP regenera `resolv.conf` en cada arranque y borraría lo que se ponga a mano.

Se comprueba con `ip -br a`, `ip route`, `ping -c 2 10.0.10.1` e `ip neigh show 10.0.10.1`. Resultado: la tarjeta tiene solo `10.0.10.10/24`, la ruta por defecto es `via 10.0.10.1`, y el `ping` **falla**, como debe ser, porque la DMZ no tiene reglas y pfSense lo bloquea todo. Lo que demuestra que la VLAN 10 funciona es `ip neigh`, que muestra la dirección MAC de pfSense con estado `REACHABLE`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `02-ip-fija`: `ip -br a`, `ip route` y `ip neigh show 10.0.10.1` con la MAC de pfSense.
{% endhint %}

## **3.&#x20;**<mark style="color:$warning;">**Internet temporal para instalar**</mark>

**Concepto:** la DMZ bloquea todo lo que sale de ella, así que para instalar Docker y descargar las imágenes la VM necesita internet unos minutos. Se abre con una regla **temporal** lo más estrecha posible y se borra al terminar (paso 6): solo desde `10.0.10.10`, solo hacia destinos que no sean red privada, y solo a los puertos 53, 80 y 443.

En pfSense se crea el alias de puertos `PUERTOS_INSTALACION` (53, 80 y 443). El alias de redes `RED_INTERNA` (`10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16`) ya existía. Después, en _Firewall → Rules → OPT1DMZ_, la regla:

| Campo              | Valor                               |
| ------------------ | ----------------------------------- |
| Acción             | Pass, IPv4, TCP/UDP                 |
| Origen             | `10.0.10.10`                        |
| Destino            | `RED_INTERNA` con **Invert match**  |
| Puertos de destino | alias `PUERTOS_INSTALACION`         |
| Log                | Marcado                             |
| Descripción        | `TEMPORAL instalar Docker - BORRAR` |

Se comprueba desde la VM con `apt update`, que debe descargar de `deb.debian.org` sin errores. El `ping` no sirve de prueba, porque la regla no deja pasar ICMP.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `03-regla-temporal-dmz`: la regla temporal en OPT1DMZ y el `apt update` funcionando.
{% endhint %}

## **4.&#x20;**<mark style="color:$warning;">**Docker y Compose**</mark>

Se instalan desde los repositorios de Debian, que es más simple que añadir los de Docker y sobra para este proyecto. Los paquetes son `docker.io` y `docker-compose`, más `curl` y `tcpdump` para hacer pruebas; después se activa el servicio con `systemctl enable --now docker` y se comprueba con `docker --version`, `docker compose version` y `docker run --rm hello-world`.

Resultado: Docker 26.1.5 y Compose 2.26.1 (el comando se escribe `docker compose`, con espacio). `hello-world` descarga una imagen mínima y muestra `Hello from Docker!`, lo que demuestra que la regla temporal deja bajar imágenes. Al terminar la actualización, el servicio `needrestart` ofrece reiniciar servicios y se aceptan los marcados por defecto.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `04-docker-version`: versiones de Docker y Compose y la salida de `hello-world`.
{% endhint %}

## **5.&#x20;**<mark style="color:$warning;">**Descargar las imágenes**</mark>

Las tres imágenes se bajan con `docker pull` mientras hay internet:

| Imagen                 | Tamaño | Antigüedad |
| ---------------------- | ------ | ---------- |
| `cowrie/cowrie`        | 276 MB | Reciente   |
| `dinotools/dionaea`    | 183 MB | 6 años     |
| `vulnerables/web-dvwa` | 712 MB | 6 años     |

En conjunto ocupan unos 1,2 GB del disco de 10 GiB.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `05-docker-images`: la salida de `docker images` con las tres imágenes.
{% endhint %}

## **6.&#x20;**<mark style="color:$warning;">**Cerrar internet**</mark>

Con todo descargado, se borra la regla temporal de OPT1DMZ y el alias `PUERTOS_INSTALACION`, y se aplica. La DMZ vuelve a quedar sin salida: un honeypot comprometido no debe poder atacar a terceros ni descargar herramientas. Desde la VM, una petición web con `curl` termina con `Resolving timed out` y el `ping` a `ct-db` (`10.0.20.11`) pierde el 100 % de los paquetes.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `06-internet-cerrado`: el `curl` y el `ping` fallando.
{% endhint %}

## **7.&#x20;**<mark style="color:$warning;">**Docker Compose con los tres honeypots**</mark>

**Decisiones de diseño:**

* **Cada honeypot en su propia red Docker**, para que no puedan hablar entre ellos.
* **Volúmenes en la VM** para los registros y el malware capturado, de modo que no se pierden si se recrea un contenedor y Wazuh podrá leerlos en la Fase 5.
* **Límite de memoria por contenedor**, porque la VM solo tiene 1 GiB.
* **Reinicio automático** (`unless-stopped`) para que levanten solos al encender la VM.

Las carpetas cuelgan de `/opt/honeypots/data`: `cowrie/{log,downloads}`, `dionaea/log`, `dionaea/lib/{ftp/root,tftp/root,http/root,upnp/root,binaries,bistreams}` y `dvwa/log`, con permisos amplios de forma provisional (ver las limitaciones del final). El fichero `/opt/honeypots/docker-compose.yml`:

```yaml
services:
  cowrie:
    image: cowrie/cowrie:latest
    container_name: cowrie
    restart: unless-stopped
    mem_limit: 200m
    environment:
      COWRIE_TELNET_ENABLED: "yes"
      COWRIE_HONEYPOT_HOSTNAME: srv-prod01
    ports:
      - "2222:2222"
      - "2223:2223"
    volumes:
      - ./data/cowrie/log:/cowrie/cowrie-git/var/log/cowrie
      - ./data/cowrie/downloads:/cowrie/cowrie-git/var/lib/cowrie/downloads
    networks: [cowrie_net]

  dionaea:
    image: dinotools/dionaea:latest
    container_name: dionaea
    restart: unless-stopped
    mem_limit: 200m
    ports:
      - "21:21"
      - "445:445"
      - "1433:1433"
      - "3306:3306"
    volumes:
      - ./data/dionaea/log:/opt/dionaea/var/log/dionaea
      - ./data/dionaea/lib:/opt/dionaea/var/lib/dionaea
    networks: [dionaea_net]

  dvwa:
    image: vulnerables/web-dvwa:latest
    container_name: dvwa
    restart: unless-stopped
    mem_limit: 400m
    ports:
      - "8080:80"
    volumes:
      - ./data/dvwa/log:/var/log/apache2
    networks: [dvwa_net]

networks:
  cowrie_net:
  dionaea_net:
  dvwa_net:
```

Se valida y se levanta desde `/opt/honeypots`, que es donde Compose busca el fichero, con `docker compose config -q`, `docker compose config --services`, `docker compose up -d` y `docker compose ps`.

Resultado: `config -q` no imprime nada, `--services` lista `cowrie`, `dionaea` y `dvwa`, y `ps` muestra los tres contenedores en marcha. Con los tres funcionando, la VM usa unos 552 MiB y quedan unos 414 MiB disponibles.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `07-compose-ps`: `docker compose up -d`, `docker compose ps` y `free -h`.
{% endhint %}

Antes de tocar el firewall se prueba en local que responden: DVWA contesta con una redirección a su login, Cowrie deja entrar por el puerto 2222 con cualquier contraseña a un falso `srv-prod01` y anota cada comando en `cowrie.json`, y `ss -tlnp` muestra los siete puertos en escucha.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `08-prueba-local`: la entrada a Cowrie y el fichero `cowrie.json` con los comandos.
{% endhint %}
