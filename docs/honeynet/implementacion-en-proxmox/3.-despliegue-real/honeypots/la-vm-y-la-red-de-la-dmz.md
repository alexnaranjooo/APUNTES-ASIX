---
description: >-
  La VM de honeypots en la DMZ: clon de la plantilla, IP fija, internet temporal
  para instalar y cierre posterior, con las reglas de pfSense.
---

# La VM y la red de la DMZ

## <mark style="color:$warning;">**Objetivo**</mark>

Una sola VM, `vm-honeypots`, en la **DMZ (VLAN 10)** aloja los honeypots. Si un atacante compromete uno, se queda dentro de esa VM: pfSense impide que la DMZ inicie conexiones hacia ninguna otra red.

Esta página cubre todo lo que **no es Docker**: la VM, su IP, y la apertura y el cierre de internet. Los honeypots en sí (Cowrie, Dionaea y DVWA, en contenedores Docker) están en [Docker y los honeypots](docker-y-los-honeypots.md).

El orden real del montaje es: pasos 1 a 3 de esta página, luego los pasos 1 y 2 de la página de Docker (instalar y descargar las imágenes), luego el paso 4 de esta página (cerrar internet) y, por último, el paso 3 de la página de Docker (levantar los honeypots).

## <mark style="color:$warning;">**1. La VM**</mark>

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

## <mark style="color:$warning;">**2. IP fija**</mark>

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

## <mark style="color:$warning;">**3. Internet temporal para instalar**</mark>

**Concepto:** la DMZ bloquea todo lo que sale de ella, así que para instalar Docker y descargar las imágenes la VM necesita internet unos minutos. Se abre con una regla **temporal** lo más estrecha posible y se borra al terminar (paso 4): solo desde `10.0.10.10`, solo hacia destinos que no sean red privada, y solo a los puertos 53, 80 y 443.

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

Con internet abierto, se sigue con los pasos 1 y 2 de [Docker y los honeypots](docker-y-los-honeypots.md): instalar Docker y descargar las imágenes.

## <mark style="color:$warning;">**4. Cerrar internet**</mark>

Cuando las imágenes ya están descargadas, se borra la regla temporal de OPT1DMZ y el alias `PUERTOS_INSTALACION`, y se aplica. La DMZ vuelve a quedar sin salida: un honeypot comprometido no debe poder atacar a terceros ni descargar herramientas. Se comprueba desde la VM:

```bash
curl -m 5 -I https://deb.debian.org
ping -c 2 10.0.20.11
```

Resultado: el `curl` termina con `Resolving timed out` y el `ping` a `ct-db` pierde el 100 % de los paquetes.

<figure><img src="../../../../.gitbook/assets/06-internet-cerrado-a-curl.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/06-internet-cerrado-b-ping-ct-db.png" alt=""><figcaption></figcaption></figure>

Solo entonces se levantan los honeypots: paso 3 de [Docker y los honeypots](docker-y-los-honeypots.md).
