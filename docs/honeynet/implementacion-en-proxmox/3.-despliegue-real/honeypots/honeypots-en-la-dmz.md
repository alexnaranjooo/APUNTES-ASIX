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

<figure><img src="../../../../.gitbook/assets/01-vm-hardware-a.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/01-vm-hardware-b-tarjeta-red.png" alt=""><figcaption></figcaption></figure>

Como es un clon, hay que darle identidad propia para que no comparta nombre ni claves SSH con la plantilla. En la consola de la VM, como `root`:

```bash
ssh-keygen -A
systemctl restart ssh
hostnamectl set-hostname vm-honeypots
cd /etc
nano hosts
```

En `hosts` se cambia el nombre antiguo (`debian13-base`) por `vm-honeypots` en la línea `127.0.1.1`.

## **2.&#x20;**<mark style="color:$warning;">**IP fija**</mark>

La DMZ no tiene servidor DHCP, así que la VM lleva IP fija: `10.0.10.10/24`, con `10.0.10.1` (pfSense) como puerta de enlace. Se edita el fichero de interfaces de red:

```bash
cd /etc/network
nano interfaces
```

El bloque de la tarjeta (`ens18`) debe quedar así, y es el **único** bloque de esa tarjeta (se borran las líneas `allow-hotplug` y `inet dhcp` que venían de la plantilla):

```
auto ens18
iface ens18 inet static
        address 10.0.10.10/24
        gateway 10.0.10.1
```

El DNS se fija también en `resolv.conf.head`, porque el cliente DHCP regenera `resolv.conf` en cada arranque y borraría lo que se ponga a mano:

```bash
cd /etc
echo "nameserver 1.1.1.1" > resolv.conf.head
echo "nameserver 1.1.1.1" > resolv.conf
reboot
```

Después de reiniciar se comprueba:

```bash
ip -br a
ip route
ping -c 2 10.0.10.1
ip neigh show 10.0.10.1
```

Resultado: la tarjeta tiene solo `10.0.10.10/24`, la ruta por defecto es `via 10.0.10.1`, y el `ping` **falla**, como debe ser, porque la DMZ no tiene reglas y pfSense lo bloquea todo. Lo que demuestra que la VLAN 10 funciona es `ip neigh`, que muestra la dirección MAC de pfSense con estado `REACHABLE`.

<figure><img src="../../../../.gitbook/assets/02-ip-fija-a-ip-ruta-interfaces.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/02-ip-fija-b-ip-neigh-MAC-pfSense.png" alt=""><figcaption></figcaption></figure>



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

```bash
apt update
```

<figure><img src="../../../../.gitbook/assets/03-alias-ip-RED_INTERNA.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/03-alias-puertos-PUERTOS_WEB.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-12-02 162425.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/03-apt-update-funcionando.png" alt=""><figcaption></figcaption></figure>

## **4.&#x20;**<mark style="color:$warning;">**Docker y Compose**</mark>

Se instalan desde los repositorios de Debian, que es más simple que añadir los de Docker y sobra para este proyecto. `curl` y `tcpdump` se instalan ahora porque después la VM ya no tendrá internet:

```bash
apt upgrade -y
apt install -y curl tcpdump docker.io docker-compose
systemctl enable --now docker
docker --version
docker compose version
docker run --rm hello-world
```

Resultado: Docker 26.1.5 y Compose 2.26.1 (el comando se escribe `docker compose`, con espacio). `hello-world` descarga una imagen mínima y muestra `Hello from Docker!`, lo que demuestra que la regla temporal deja bajar imágenes. Al terminar la actualización, el servicio `needrestart` ofrece reiniciar servicios y se aceptan los marcados por defecto.

<figure><img src="../../../../.gitbook/assets/04-docker-hello-world.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/04-docker-version-compose.png" alt=""><figcaption></figcaption></figure>



## **5.&#x20;**<mark style="color:$warning;">**Descargar las imágenes**</mark>

Una a una, esperando a que termine cada descarga (si se corta con `Ctrl+C`, se repite):

```bash
docker pull cowrie/cowrie
docker pull dinotools/dionaea
docker pull vulnerables/web-dvwa
docker images
```

| Imagen                 | Tamaño | Antigüedad |
| ---------------------- | ------ | ---------- |
| `cowrie/cowrie`        | 276 MB | Reciente   |
| `dinotools/dionaea`    | 183 MB | 6 años     |
| `vulnerables/web-dvwa` | 712 MB | 6 años     |

En conjunto ocupan unos 1,2 GB del disco de 10 GiB.

<figure><img src="../../../../.gitbook/assets/05-docker-images.png" alt=""><figcaption></figcaption></figure>

## **6.&#x20;**<mark style="color:$warning;">**Cerrar internet**</mark>

Con todo descargado, se borra la regla temporal de OPT1DMZ y el alias `PUERTOS_INSTALACION`, y se aplica. La DMZ vuelve a quedar sin salida: un honeypot comprometido no debe poder atacar a terceros ni descargar herramientas. Se comprueba desde la VM:

```bash
curl -m 5 -I https://deb.debian.org
ping -c 2 10.0.20.11
```

Resultado: el `curl` termina con `Resolving timed out` y el `ping` a `ct-db` pierde el 100 % de los paquetes.

<figure><img src="../../../../.gitbook/assets/06-internet-cerrado-a-curl.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/06-internet-cerrado-b-ping-ct-db.png" alt=""><figcaption></figcaption></figure>

## **7.&#x20;**<mark style="color:$warning;">**Docker Compose con los tres honeypots**</mark>

**Decisiones de diseño:**

* **Cada honeypot en su propia red Docker**, para que no puedan hablar entre ellos.
* **Volúmenes en la VM** para los registros y el malware capturado, de modo que no se pierden si se recrea un contenedor y Wazuh podrá leerlos en la Fase 5.
* **Límite de memoria por contenedor**, porque la VM solo tiene 1 GiB.
* **Reinicio automático** (`unless-stopped`) para que levanten solos al encender la VM.

Primero las carpetas de datos. El `chmod 777` es provisional (ver las limitaciones de la página siguiente):

```bash
mkdir -p /opt/honeypots/data/cowrie/{log,downloads}
mkdir -p /opt/honeypots/data/dionaea/log
mkdir -p /opt/honeypots/data/dionaea/lib/{ftp/root,tftp/root,http/root,upnp/root,binaries,bistreams}
mkdir -p /opt/honeypots/data/dvwa/log
chmod -R 777 /opt/honeypots/data
cd /opt/honeypots
nano docker-compose.yml
```

En el editor se pega este contenido (se guarda con `Ctrl+O`, Enter y `Ctrl+X`). Las sangrías son de **dos espacios** y no puede haber espacios al final de ninguna línea:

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

Se valida y se levanta, siempre desde `/opt/honeypots`, que es donde Compose busca el fichero:

```bash
cd /opt/honeypots
docker compose config -q
docker compose config --services
docker compose up -d
docker compose ps
free -h
```

Resultado: `config -q` no imprime nada, `--services` lista `cowrie`, `dionaea` y `dvwa`, y `ps` muestra los tres contenedores en marcha. Con los tres funcionando, la VM usa unos 552 MiB y quedan unos 414 MiB disponibles.

<figure><img src="../../../../.gitbook/assets/07-compose-a-config-services.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/07-compose-b-up.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/07-compose-c-ps.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/07-compose-d-free-memoria.png" alt=""><figcaption></figcaption></figure>



Antes de tocar el firewall se prueba en local que responden:

```bash
curl -sI http://localhost:8080 | head -3
ssh -p 2222 -o StrictHostKeyChecking=no root@localhost
tail -n 5 data/cowrie/log/cowrie.json
ss -tlnp | grep -E ':(21|445|1433|3306|2222|2223|8080) '
```

En la sesión de Cowrie se escribe cualquier contraseña, un par de comandos (`whoami`, `ls`) y `exit`. DVWA contesta con una redirección a su login, Cowrie anota cada comando en `cowrie.json`, y `ss` muestra los siete puertos en escucha.

<figure><img src="../../../../.gitbook/assets/08-prueba-local-a-curl-dvwa.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/08-prueba-local-b-ssh-cowrie.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/08-prueba-local-c-cowrie-json.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/08-prueba-local-d-ss-puertos.png" alt=""><figcaption></figcaption></figure>

