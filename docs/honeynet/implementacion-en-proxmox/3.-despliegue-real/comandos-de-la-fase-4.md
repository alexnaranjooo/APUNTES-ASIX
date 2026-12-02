---
description: Los comandos literales de la Fase 4, en orden, para copiar y pegar.
---

# Comandos de la Fase 4

Los comandos exactos de las páginas Honeypots en la DMZ y Reglas y pruebas de los honeypots, en orden. Todos se ejecutan como `root` en `vm-honeypots`, salvo que se diga otra cosa.

## <mark style="color:$warning;">**Paso 1: identidad de la VM**</mark>

```bash
ssh-keygen -A
systemctl restart ssh
hostnamectl set-hostname vm-honeypots
cd /etc
nano hosts
```

En `hosts` se cambia el nombre antiguo por `vm-honeypots`.

## <mark style="color:$warning;">**Paso 2: IP fija y DNS**</mark>

```bash
cd /etc/network
nano interfaces
```

El fichero debe tener este único bloque para la tarjeta:

```
auto ens18
iface ens18 inet static
        address 10.0.10.10/24
        gateway 10.0.10.1
```

El DNS se pone en dos ficheros de `/etc`:

```bash
cd /etc
nano resolv.conf.head
nano resolv.conf
```

En los dos va una sola línea: `nameserver 1.1.1.1`. Después se reinicia y se comprueba:

```bash
reboot
ip -br a
ip route
ip neigh show 10.0.10.1
```

## <mark style="color:$warning;">**Paso 4: Docker y Compose**</mark>

Con la regla temporal de pfSense ya activa:

```bash
apt update
apt upgrade -y
apt install -y curl tcpdump docker.io docker-compose
systemctl enable --now docker
docker --version
docker compose version
docker run --rm hello-world
```

## <mark style="color:$warning;">**Paso 5: imágenes**</mark>

Una a una, esperando a que termine cada descarga:

```bash
docker pull cowrie/cowrie
docker pull dinotools/dionaea
docker pull vulnerables/web-dvwa
docker images
```

## <mark style="color:$warning;">**Paso 6: comprobar que internet está cerrado**</mark>

Después de borrar la regla temporal en pfSense:

```bash
curl -m 5 -I https://deb.debian.org
ping -c 2 10.0.20.11
```

## <mark style="color:$warning;">**Paso 7: carpetas y Compose**</mark>

```bash
mkdir -p /opt/honeypots/data/cowrie/{log,downloads}
mkdir -p /opt/honeypots/data/dionaea/log
mkdir -p /opt/honeypots/data/dionaea/lib/{ftp/root,tftp/root,http/root,upnp/root,binaries,bistreams}
mkdir -p /opt/honeypots/data/dvwa/log
chmod -R 777 /opt/honeypots/data
cd /opt/honeypots
nano docker-compose.yml
```

En el editor se pega el contenido del fichero que está en la página Honeypots en la DMZ (paso 7). Se guarda con `Ctrl+O`, Enter y `Ctrl+X`. Después, siempre desde `/opt/honeypots`:

```bash
docker compose config -q
docker compose config --services
docker compose up -d
docker compose ps
free -h
```

Pruebas en local:

```bash
curl -sI http://localhost:8080 | head -3
ssh -p 2222 -o StrictHostKeyChecking=no root@localhost
tail -n 5 data/cowrie/log/cowrie.json
ss -tlnp | grep -E ':(21|445|1433|3306|2222|2223|8080) '
```

En la sesión de Cowrie se escribe cualquier contraseña, unos comandos como `whoami` y `uname -a`, y `exit`.

## <mark style="color:$warning;">**Paso 8: reglas de bloqueo desde la DMZ**</mark>

Con las reglas de pfSense ya creadas, desde `vm-honeypots`:

```bash
ping -c 2 10.0.20.11
ping -c 2 10.0.40.10
ping -c 2 10.0.30.1
```

Los tres deben perder el 100 % de los paquetes.
