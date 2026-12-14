---
description: >-
  Docker y Docker Compose en la VM de honeypots: por qué Docker dentro de una
  VM, instalación, imágenes, el docker-compose.yml con Cowrie, Dionaea y DVWA, y
  las pruebas en local.
---

# Docker y los honeypots

## <mark style="color:$warning;">**Por qué Docker, y por qué dentro de una VM**</mark>

Los tres honeypots (Cowrie, Dionaea y DVWA) van cada uno en su **contenedor Docker**: la imagen ya viene preparada, se arranca o se borra en segundos y no ensucia el sistema de la VM. Cada honeypot vive además en su propia red Docker, para que no puedan hablar entre ellos.

Los contenedores Docker están dentro de la VM `vm-honeypots` y no en un contenedor LXC de Proxmox a propósito. Un LXC comparte el kernel con el propio Proxmox, así que si un atacante lograra salir del honeypot, estaría a un paso de la máquina que controla todo. Con la VM hay una segunda barrera: el atacante tendría que salir del contenedor Docker y después de la VM. El precio es la memoria de la VM, por eso solo tiene 1 GiB y se limita lo que gasta cada contenedor.

La VM, su IP y las reglas de internet están en [La VM y la red de la DMZ](la-vm-y-la-red-de-la-dmz.md). Esta página empieza cuando la VM ya existe y tiene internet temporal.

## <mark style="color:$warning;">**Qué se despliega**</mark>

<table><thead><tr><th width="100">Honeypot</th><th width="187">Imagen</th><th width="339">Qué simula</th><th width="253">Puertos</th></tr></thead><tbody><tr><td>Cowrie</td><td><code>cowrie/cowrie</code></td><td>Servidor SSH y Telnet falso (<code>srv-prod01</code>) que acepta casi cualquier contraseña y anota cada comando</td><td><p>· 2222 (SSH)</p><p>· 2223 (Telnet)</p></td></tr><tr><td>Dionaea</td><td><code>dinotools/dionaea</code></td><td>Servicios de red falsos (FTP, SMB, SQL Server y MySQL) que capturan las conexiones y el malware</td><td><p>· 21</p><p>· 445</p><p>· 1433</p><p>· 3306</p></td></tr><tr><td>DVWA</td><td><code>vulnerables/web-dvwa</code></td><td>Aplicación web vulnerable a propósito</td><td>· 8080</td></tr></tbody></table>

Todas las carpetas de datos cuelgan de `/opt/honeypots` en la VM. Cowrie usa el 2222 y el 2223 para no tocar el SSH real de la VM; en la Fase 7, en la VPS, una redirección del 22 al 2222 lo dejará como un SSH normal para los atacantes. Dionaea no usa el 80, así que no choca con DVWA, que va por el 8080.

## <mark style="color:$warning;">**1. Docker y Compose**</mark>

Se instalan desde los repositorios de Debian, que es más simple que añadir los de Docker y sobra para este proyecto. Hace falta la regla temporal de internet (paso 3 de [La VM y la red de la DMZ](la-vm-y-la-red-de-la-dmz.md)). `curl` y `tcpdump` se instalan ahora porque después la VM ya no tendrá internet:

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

## <mark style="color:$warning;">**2. Descargar las imágenes**</mark>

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

{% hint style="warning" %}
Con todas las imágenes descargadas, **hay que cerrar internet** antes de levantar los honeypots: es el paso 4 de [La VM y la red de la DMZ](la-vm-y-la-red-de-la-dmz.md).
{% endhint %}

## <mark style="color:$warning;">**3. Docker Compose con los tres honeypots**</mark>

**Decisiones de diseño:**

* **Cada honeypot en su propia red Docker**, para que no puedan hablar entre ellos.
* **Volúmenes en la VM** para los registros y el malware capturado, de modo que no se pierden si se recrea un contenedor y Wazuh podrá leerlos en la Fase 5.
* **Límite de memoria por contenedor**, porque la VM solo tiene 1 GiB.
* **Reinicio automático** (`unless-stopped`) para que levanten solos al encender la VM.

Primero las carpetas de datos. El `chmod 777` es provisional (ver las limitaciones en [Reglas y pruebas de los honeypots](reglas-y-pruebas-de-los-honeypots.md)):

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

## <mark style="color:$warning;">**4. Probar que responden, en local**</mark>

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

Las reglas de pfSense para que se pueda atacar desde fuera, las pruebas desde el cliente y las limitaciones están en [Reglas y pruebas de los honeypots](reglas-y-pruebas-de-los-honeypots.md).
