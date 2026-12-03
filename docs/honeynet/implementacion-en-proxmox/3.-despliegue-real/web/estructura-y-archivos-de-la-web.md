---
description: >-
  Carpetas de la web, por qué solo public/ es accesible y cómo se pasan los
  archivos a ct-web.
---

# Estructura y archivos de la web

La idea de la estructura es sencilla: **el código y las credenciales viven fuera de la carpeta que sirve nginx**. Así, aunque algo fallara en la configuración, nadie podría descargar la lógica de la web ni el archivo con las claves de la base de datos.

## <mark style="color:$warning;">**Estructura de carpetas**</mark>

```
/var/www/honeynet.lan/
├── public/        ← lo único que sirve nginx
│   ├── index.php          (vídeo de entrada)
│   ├── inicio.php, about-us.php, sectores.php, planes.php, contacto.php, 404.php
│   ├── admin/             (login, resumen, mensajes, planes, usuarios, ataques)
│   └── assets/            (css, js, imágenes, fuentes y Bootstrap, todo en local)
├── app/           ← lógica: conexión a la BD, sesiones, CSRF, plantillas
│   ├── bootstrap.php, admin.php
│   ├── views/layout.php
│   └── bin/crear-admin.php
└── config/
    ├── db.example.php     (plantilla sin claves)
    └── db.php             (claves reales: no se sube a ningún sitio)
```

Todo es local: Bootstrap 5.3 y la tipografía Inter van dentro de `assets/`, sin CDNs. Así la política de seguridad del navegador (CSP) puede ser estricta y la web no depende de internet.

## <mark style="color:$warning;">**Cómo habla la web con la base de datos**</mark>

Todo pasa por una función, `llamar()`, que solo acepta nombres de procedimiento del tipo `sp_algo` y los ejecuta con consultas preparadas (`CALL sp_algo(?, ?)`). La web no construye SQL a mano, así que no hay inyección posible por ese camino.

Hay dos perfiles de conexión, definidos en `config/db.php`:

| Perfil    | Usuario de BD | Para qué                                                 |
| --------- | ------------- | -------------------------------------------------------- |
| `publico` | `web_app`     | Zona pública: listar planes y sectores, guardar mensajes |
| `admin`   | `web_admin`   | Panel: cambiar estados, precios, usuarios                |

`web_admin` no puede listar planes ni sectores, así que el panel los lee con el perfil público.

## <mark style="color:$warning;">**Pasar los archivos a ct-web**</mark>

La web se prepara en el PC y se empaqueta en un zip (`web-honeynet.zip`). El camino hasta el contenedor tiene tres saltos: PC → Proxmox → contenedor.

### <mark style="color:$warning;">**Paso 1: del PC a Proxmox**</mark>

Desde PowerShell en el PC (no desde la consola de Proxmox):

```powershell
scp web-honeynet.zip root@192.168.135.24:/root/
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — 03-scp-web: el `scp` terminado en PowerShell.
{% endhint %}

### <mark style="color:$warning;">**Paso 2: de Proxmox al contenedor**</mark>

En la consola del nodo, `pct push` copia un archivo dentro del contenedor 610 (`ct-web`):

```bash
pct push 610 /root/web-honeynet.zip /root/web-honeynet.zip
```

### <mark style="color:$warning;">**Paso 3: descomprimir en ct-web**</mark>

Dentro de `ct-web` (`pct enter 610`). El contenedor es mínimo, así que puede faltar `unzip`:

```bash
apt install -y unzip
unzip -o /root/web-honeynet.zip -d /var/www/
ls -R /var/www/honeynet.lan | head -n 30
```

Debe salir `honeynet.lan` con `public/`, `app/` y `config/`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 03-web-archivos: el `ls` con la estructura de carpetas ya en `ct-web`.
{% endhint %}

### <mark style="color:$warning;">**Paso 4: credenciales de la base de datos**</mark>

Se parte de la plantilla y se rellena con los datos de los usuarios `web_app` y `web_admin` de `ct-db`:

```bash
cd /var/www/honeynet.lan/config
cp db.example.php db.php
nano db.php
```

{% hint style="warning" %}
`db.php` contiene las claves de la base de datos. Nunca se incluye en el zip ni en capturas ni en esta documentación.
{% endhint %}

### <mark style="color:$warning;">**Paso 5: permisos**</mark>

El propietario es `root` y el grupo `www-data` solo puede leer, así que PHP puede ejecutar la web pero no modificarla. Los demás usuarios no ven nada. `db.php` queda aún más cerrado:

```bash
chown -R root:www-data /var/www/honeynet.lan
chmod -R u=rwX,g=rX,o= /var/www/honeynet.lan
chmod 640 /var/www/honeynet.lan/config/db.php
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — 03-web-permisos: `ls -la` de la carpeta y de `config/` con los permisos.
{% endhint %}

### <mark style="color:$warning;">**Comprobar la conexión con ct-db**</mark>

Antes de seguir, se comprueba que `ct-web` llega al puerto 3306 de `ct-db` (si no, hay que revisar la regla de pfSense de la VLAN 60):

```bash
nc -zv 10.0.20.11 3306
```

Debe responder `open`.
