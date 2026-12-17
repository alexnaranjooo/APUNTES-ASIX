---
description: >-
  Copias cifradas con Restic y estrategia 3-2-1: repositorio local y copia fuera
  de sitio en Backblaze B2.
---

# Copias cifradas con Restic y Backblaze B2 (3-2-1)

## <mark style="color:$warning;">**Objetivo**</mark>

Guardar las copias del proyecto en un repositorio **cifrado y deduplicado** con Restic, siguiendo la estrategia **3-2-1**, automatizarlas con un timer de systemd, aplicar una política de retención y **probar la restauración**.

Esta página continúa [Copias de seguridad con ct-backup](copias-de-seguridad-con-ct-backup.md): allí `rsync` trae los datos a `ct-backup` con el modelo pull; aquí Restic los guarda cifrados y los copia fuera del PC.

## <mark style="color:$warning;">**Qué se copia y cuándo**</mark>

| Dato                         | Origen         | Cómo llega a ct-backup                                   | Frecuencia                                                                  |
| ---------------------------- | -------------- | -------------------------------------------------------- | --------------------------------------------------------------------------- |
| Base de datos `honeypot_web` | `ct-db`        | Volcado `mariadb-dump` a las 02:50 y `rsync` a las 03:00 | Diaria: cambia con cada mensaje o inicio de sesión                          |
| Web y configuración de nginx | `ct-web`       | `tar.gz` a las 02:55 y `rsync` a las 03:00               | Diaria: cambia poco, pero la copia es pequeña y Restic solo guarda lo nuevo |
| Datos de los honeypots       | `vm-honeypots` | Todavía no entran en el pull                             | Pendiente (ver Limitaciones)                                                |

Restic hace un _snapshot_ de `/srv/backups` cada día a las **04:00 UTC**, una hora después de que termine el `rsync` (las horas del contenedor van en UTC; en Barcelona son las 05:00).

## <mark style="color:$warning;">**La estrategia 3-2-1**</mark>

Tres copias de los datos, en dos medios distintos y una de ellas fuera de sitio.

```mermaid
flowchart LR
    DB[("ct-db<br/>copia 1")]
    WEB["ct-web<br/>copia 1"]
    BK["ct-backup<br/>/srv/backups"]
    LOCAL[("Repositorio Restic local<br/>copia 2 · cifrada")]
    B2[("Backblaze B2<br/>copia 3 · cifrada · offsite")]
    DB -- "rsync pull 03:00" --> BK
    WEB -- "rsync pull 03:00" --> BK
    BK -- "restic backup 04:00" --> LOCAL
    LOCAL -- "restic copy" --> B2
```

| Copia | Dónde                                                   | Medio                          |
| ----- | ------------------------------------------------------- | ------------------------------ |
| 1     | Datos en producción (`ct-db`, `ct-web`)                 | Disco del PC 1                 |
| 2     | Repositorio Restic en `ct-backup` (`/srv/restic/local`) | Disco del PC 1                 |
| 3     | Repositorio Restic en un bucket de Backblaze B2         | Nube, fuera de sitio y cifrada |

Las copias 1 y 2 comparten el mismo PC. La separación real la aporta la **copia 3**, que está en otro medio, en otro sitio y cifrada antes de salir de `ct-backup`.

## <mark style="color:$warning;">**Por qué Restic**</mark>

Cifra todo con AES-256, deduplica (si un fichero no cambia no se vuelve a guardar), guarda cada copia como un _snapshot_ que se puede restaurar entero o por partes y habla de forma nativa con Backblaze B2. Es un único binario, sin servidor.

## <mark style="color:$warning;">**Por qué Backblaze B2 como copia 3**</mark>

| Opción                  | Problema                                                                                                                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Proxmox 2 (otro PC)     | Está en la misma sala, así que no es fuera de sitio. Además obligaría a abrir acceso desde la red de servidores hacia un Proxmox, que es red de gestión y no debe ser alcanzable desde otras zonas |
| Google Drive con rclone | La aplicación de Google que trae rclone por defecto está limitada y rechaza la autorización (ver Problemas). Con una aplicación propia en modo pruebas, el token caduca a los 7 días               |
| **Backblaze B2**        | 10 GB gratis, soporte nativo en Restic, sin OAuth ni tokens que caduquen y con una clave limitada a un solo bucket. Solo requiere una conexión de salida por HTTPS                                 |

***

## <mark style="color:$warning;">**Fase 1: dónde están los datos**</mark>

## **1.&#x20;**<mark style="color:$warning;">**Localizar qué se copia**</mark>

**Concepto:** `ct-backup` ya recoge los datos de los otros servidores con `rsync`. Lo más sencillo es que Restic haga snapshots de esa carpeta, sin abrir accesos nuevos a los demás contenedores.

```bash
ls /etc/cron.d
cat /etc/cron.d/pull-backups
ls -la /srv/backups
du -sh /srv/backups/*
```

El cron `pull-backups` lanza el script a las 03:00 y deja una carpeta por servidor en `/srv/backups`: `ct-db` (unos 260 KB) y `ct-web` (unos 3,2 MB).

{% hint style="info" %}
**CAPTURA PENDIENTE** — `01-cron-pull-backups`: listado de `/etc/cron.d` donde aparece `pull-backups`.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `02-srv-backups-contenido`: el cron, `ls -la /srv/backups` y el tamaño de cada carpeta.
{% endhint %}

***

## <mark style="color:$warning;">**Fase 2: repositorio cifrado y primeras copias**</mark>

## **2.&#x20;**<mark style="color:$warning;">**Instalar Restic**</mark>

```bash
apt update && apt install -y restic
restic version
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `03-restic-version`: salida de `restic version` (0.18.0).
{% endhint %}

## **3.&#x20;**<mark style="color:$warning;">**La contraseña del repositorio**</mark>

**Concepto:** Restic cifra todo con una contraseña, y sin ella las copias no se pueden abrir. Se guarda en un archivo que solo lee `root` (`chmod 600`) y se escribe sin que se muestre en pantalla, de modo que no aparece en ningún script, comando ni captura.

```bash
umask 077
mkdir -p /root/.restic
read -rsp "Contraseña del repositorio: " P; echo
printf '%s' "$P" > /root/.restic/pass
unset P
chmod 600 /root/.restic/pass
ls -l /root/.restic/pass
```

El `ls -l` debe mostrar `-rw-------`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `04-password-permisos`: los comandos y el `ls -l` con permisos `-rw-------`.
{% endhint %}

## **4.&#x20;**<mark style="color:$warning;">**Inicializar el repositorio local (copia 2)**</mark>

```bash
df -h /srv
mkdir -p /srv/restic/local
restic init --repo /srv/restic/local --password-file /root/.restic/pass
```

`restic init` crea el repositorio y genera la clave de cifrado AES-256, protegida con la contraseña.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `05-restic-init-local`: espacio libre y mensaje `created restic repository`.
{% endhint %}

## **5.&#x20;**<mark style="color:$warning;">**Primera copia completa**</mark>

```bash
restic -r /srv/restic/local --password-file /root/.restic/pass backup /srv/backups --tag primera
```

Procesa 64 ficheros (3,3 MiB) y añade solo unos 493 KiB al repositorio, porque Restic ya comprime y deduplica desde la primera copia.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `06-primera-copia-completa`: salida del `backup` con el ID del snapshot.
{% endhint %}

## **6.&#x20;**<mark style="color:$warning;">**Cambio simulado y deduplicación**</mark>

**Concepto:** se modifica algo pequeño y se repite la copia. Si la deduplicación funciona, Restic ve los 64 ficheros anteriores como sin cambios y solo guarda el nuevo.

```bash
echo "cambio simulado de prueba" > /srv/backups/ct-web/prueba-cambio.txt
restic -r /srv/restic/local --password-file /root/.restic/pass backup /srv/backups --tag segunda
restic -r /srv/restic/local --password-file /root/.restic/pass snapshots
```

Resultado: `1 new` y `64 unmodified`, con solo **2,369 KiB guardados** frente a los 476 KiB de la primera copia. Es la prueba de que la copia es incremental.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `07-segunda-copia-dedup`: el segundo `backup` (`1 new, 64 unmodified`) y el listado con los dos snapshots.
{% endhint %}

***

## <mark style="color:$warning;">**Fase 3: automatización y retención**</mark>

## **7.&#x20;**<mark style="color:$warning;">**El script de copia y retención**</mark>

**Concepto:** el timer necesita un script que haga tres cosas seguidas: copiar, aplicar la retención (conservar **7 diarias, 4 semanales y 6 mensuales** y borrar el resto con `forget --prune`) y verificar el repositorio con `check`. Usa rutas absolutas y lee la contraseña del archivo `600`, así que no hay credenciales dentro del script.

```bash
#!/bin/bash
set -euo pipefail
export RESTIC_REPOSITORY=/srv/restic/local
export RESTIC_PASSWORD_FILE=/root/.restic/pass

/usr/bin/restic backup /srv/backups --tag diaria
/usr/bin/restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
/usr/bin/restic check
```

Se guarda en `/usr/local/sbin/proyecto-backup.sh` con permisos `700` y se prueba a mano. Termina con `no errors were found`.

La retención borró el snapshot `segunda`: los tres son del mismo día y `--keep-daily` conserva solo el último de cada día. Con una copia al día se irán acumulando 7 diarias, 4 semanales y 6 mensuales.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `08-script-ejecucion-backup-retencion`: inicio de la ejecución con el snapshot nuevo y la política de retención.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `09-script-ejecucion-check`: final de la ejecución con `no errors were found`.
{% endhint %}

## **8.&#x20;**<mark style="color:$warning;">**El timer de systemd**</mark>

**Concepto:** en vez de cron se usan dos unidades: el _service_ dice qué ejecutar y el _timer_ dice cuándo. `Persistent=true` hace que, si el servidor estaba apagado a esa hora, la copia se ejecute al arrancar.

`/etc/systemd/system/proyecto-backup.service`:

```ini
[Unit]
Description=Copia de seguridad HoneyNet (restic)

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/proyecto-backup.sh
```

`/etc/systemd/system/proyecto-backup.timer`:

```ini
[Unit]
Description=Copia diaria de HoneyNet a las 04:00

[Timer]
OnCalendar=*-*-* 04:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now proyecto-backup.timer
systemctl list-timers proyecto-backup.timer --no-pager
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `10-timer-list-timers`: `list-timers` con la próxima ejecución a las 04:00.
{% endhint %}

***

## <mark style="color:$warning;">**Fase 4: prueba de recuperación ante desastres**</mark>

## **9.&#x20;**<mark style="color:$warning;">**Simular el desastre y restaurar en un sitio aislado**</mark>

**Concepto:** una copia que no se ha restaurado no vale. Se "pierde" la carpeta de volcados de la base de datos y se recupera desde Restic hacia `/tmp/restore_test/`, sin tocar todavía nada en producción. Lo único que se borra es la copia de `ct-db` que hay en `ct-backup`: el `ct-db` real no se toca.

```bash
rm -rf /srv/backups/ct-db
ls /srv/backups
restic -r /srv/restic/local --password-file /root/.restic/pass restore latest --target /tmp/restore_test --include /srv/backups/ct-db
ls -la /tmp/restore_test/srv/backups/ct-db
```

Se recuperan 35 ficheros (244 KiB) desde el último snapshot, con los volcados diarios de la base de datos.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `11-restore-en-tmp`: borrado, restauración (`Restored 35 / 33 files/dirs`) y listado de la carpeta restaurada.
{% endhint %}

## **10.&#x20;**<mark style="color:$warning;">**Validar la integridad y devolver los datos**</mark>

Antes de sobrescribir nada se comprueba que los volcados no están corruptos y que el repositorio está sano. Después se copian de vuelta.

```bash
gzip -t /tmp/restore_test/srv/backups/ct-db/*.gz && echo "volcados OK"
restic -r /srv/restic/local --password-file /root/.restic/pass check
cp -a /tmp/restore_test/srv/backups/ct-db /srv/backups/
ls /srv/backups
```

Sale `volcados OK` y `no errors were found`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `12-integridad-check`: `gzip -t` y `restic check` sin errores.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `13-copia-de-vuelta`: `cp -a` y `ls /srv/backups` con `ct-db` y `ct-web`.
{% endhint %}

Para terminar se limpian los restos de las pruebas:

```bash
rm -rf /tmp/restore_test
rm -f /srv/backups/ct-web/prueba-cambio.txt
```

***

## <mark style="color:$warning;">**Fase 5: copia fuera de sitio en Backblaze B2**</mark>

## **11.&#x20;**<mark style="color:$warning;">**Crear el bucket**</mark>

**Concepto:** un _bucket_ es la carpeta raíz en la nube donde Restic guarda el repositorio. Va cifrado de origen, así que Backblaze solo ve datos ilegibles.

En _B2 Cloud Storage → Buckets → Crear un Bucket_:

| Ajuste                | Valor                                                                         |
| --------------------- | ----------------------------------------------------------------------------- |
| Nombre                | `honeynet-backups-2027` (único en todo B2)                                    |
| Archivos en el bucket | Privado                                                                       |
| Cifrado por defecto   | El que viene                                                                  |
| Object Lock           | Desactivado: con él, `restic forget --prune` no podría borrar copias antiguas |

{% hint style="info" %}
**CAPTURA PENDIENTE** — `14-b2-bucket-creado`: el bucket en la lista, privado y con Object Lock desactivado.
{% endhint %}

## **12.&#x20;**<mark style="color:$warning;">**Ciclo de vida del bucket**</mark>

Cuando Restic borra copias viejas con `forget --prune`, B2 por defecto no las elimina, solo las oculta, y ocupan espacio. En _Configuración del ciclo de vida_ se elige **Keep only the last version of the file**.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `15-b2-ciclo-de-vida`: el bucket con _Keep only the last version_.
{% endhint %}

## **13.&#x20;**<mark style="color:$warning;">**Clave de acceso limitada al bucket**</mark>

**Concepto:** no se usa la clave maestra de la cuenta, sino una que solo puede leer y escribir en este bucket. Si alguien la robara desde `ct-backup`, no tendría acceso a nada más de la cuenta.

En _Application Keys → Add a New Application Key_:

| Campo                     | Valor                        |
| ------------------------- | ---------------------------- |
| Name of Key               | `ct-backup-restic`           |
| Allow access to Bucket(s) | Solo `honeynet-backups-2027` |
| Type of Access            | Read and Write               |
| Prefijo y duración        | Vacíos                       |

{% hint style="warning" %}
La _applicationKey_ solo se muestra una vez al crear la clave. No se captura ni se copia en ningún documento: se pega directamente en el comando del paso siguiente.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `16-b2-clave-formulario`: el formulario de la clave **antes** de crearla.
{% endhint %}

## **14.&#x20;**<mark style="color:$warning;">**Guardar las credenciales en un archivo protegido**</mark>

Igual que la contraseña del repositorio: un archivo `600` y la clave escrita sin que se vea en pantalla.

```bash
umask 077
read -rp "keyID: " ID
read -rsp "applicationKey: " KEY; echo
printf "export B2_ACCOUNT_ID=%s\nexport B2_ACCOUNT_KEY='%s'\n" "$ID" "$KEY" > /root/.restic/b2.env
unset ID KEY
chmod 600 /root/.restic/b2.env
ls -l /root/.restic/b2.env
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `17-b2env-permisos`: los comandos y el `ls -l` con `-rw-------`. La línea de la applicationKey debe verse vacía.
{% endhint %}

## **15.&#x20;**<mark style="color:$warning;">**Crear el repositorio en B2 (copia 3)**</mark>

**Concepto:** se crea un repositorio gemelo del local. Con `--copy-chunker-params` copia los parámetros del repositorio local, para que `restic copy` deduplique bien y no suba datos de más.

```bash
source /root/.restic/b2.env
restic -r b2:honeynet-backups-2027:restic --password-file /root/.restic/pass init --from-repo /srv/restic/local --from-password-file /root/.restic/pass --copy-chunker-params
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `18-b2-init-repositorio`: mensaje `created restic repository … at b2:honeynet-backups-2027:restic`.
{% endhint %}

## **16.&#x20;**<mark style="color:$warning;">**Copiar los snapshots a B2**</mark>

`restic copy` pasa los snapshots del repositorio local al de Backblaze. Los datos viajan ya cifrados y solo se sube lo que falta.

```bash
restic -r b2:honeynet-backups-2027:restic --password-file /root/.restic/pass copy --from-repo /srv/restic/local --from-password-file /root/.restic/pass
restic -r b2:honeynet-backups-2027:restic --password-file /root/.restic/pass snapshots
```

{% hint style="info" %}
**CAPTURA PENDIENTE** — `19-b2-copy-snapshots`: la copia de los snapshots y el listado desde B2.
{% endhint %}

## **17.&#x20;**<mark style="color:$warning;">**Meter B2 en el script automático**</mark>

El script final hace la copia local, la retención, la verificación, la subida a B2 y la misma retención en B2. Carga él mismo las credenciales desde el archivo `600`, así que el timer no necesita nada más. Si B2 fallara (sin internet, por ejemplo), el servicio acabaría en error y se vería en `systemctl status`.

```bash
#!/bin/bash
set -euo pipefail
. /root/.restic/b2.env

R=/usr/bin/restic
LOCAL=/srv/restic/local
REMOTO=b2:honeynet-backups-2027:restic
PASS=/root/.restic/pass
RET="--keep-daily 7 --keep-weekly 4 --keep-monthly 6"

$R -r $LOCAL --password-file $PASS backup /srv/backups --tag diaria
$R -r $LOCAL --password-file $PASS forget $RET --prune
$R -r $LOCAL --password-file $PASS check
$R -r $REMOTO --password-file $PASS copy --from-repo $LOCAL --from-password-file $PASS
$R -r $REMOTO --password-file $PASS forget $RET --prune
```

En la prueba, el snapshot nuevo se guarda en local, se copia a B2 y la retención elimina el más antiguo del día en los dos repositorios.

## **18.&#x20;**<mark style="color:$warning;">**Probarlo desde systemd**</mark>

Hasta ahora el script se lanzaba a mano. El timer lo lanza el servicio, así que se ejecuta una vez a través de él para comprobar que funciona igual, sin la sesión de `root`.

```bash
systemctl start proyecto-backup.service
systemctl status proyecto-backup.service --no-pager
```

Debe salir `status=0/SUCCESS`, `Active: inactive (dead)` y `Triggered by: proyecto-backup.timer`.

{% hint style="info" %}
**CAPTURA PENDIENTE** — `23-systemd-status-ok`: el `status` del servicio con `status=0/SUCCESS`.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `24-snapshots-finales-local-y-b2`: `restic snapshots` del repositorio local y del de B2 con los mismos snapshots. Esta no está hecha todavía: se saca al final.
{% endhint %}

***

## <mark style="color:$warning;">**Evidencias que pide la actividad**</mark>

| Entregable                                         | Dónde está                      |
| -------------------------------------------------- | ------------------------------- |
| Tabla de datos respaldados, frecuencias y destinos | Sección _Qué se copia y cuándo_ |
| Esquema del flujo 3-2-1                            | Sección _La estrategia 3-2-1_   |
| Script de respaldo y purgado                       | Pasos 7 y 17                    |
| Ficheros `.service` y `.timer`                     | Paso 8                          |
| Listado de snapshots                               | Capturas 07, 19 y 24            |
| `systemctl list-timers` con la próxima ejecución   | Captura 10                      |
| Prueba de restauración en `/tmp/restore_test/`     | Capturas 11, 12 y 13            |
| Verificación con `restic check`                    | Capturas 09 y 12                |

## <mark style="color:$warning;">**Limitaciones y siguientes pasos**</mark>

* **Los honeypots no entran todavía en el pull.** Los datos de `vm-honeypots` no pasan por `ct-backup`, así que aún no están en los repositorios. Queda añadirlos al `rsync`.
* **Las copias 1 y 2 comparten el PC 1.** Lo que protege de un fallo del equipo es la copia 3 en B2.
* **Sin inmutabilidad.** Object Lock está desactivado porque impediría la retención con `forget --prune`. La copia 3 cumple el 3-2-1 por estar fuera de sitio y cifrada.
* **La clave de B2 vive en `ct-backup`.** Está en un archivo `600` y limitada a un solo bucket, pero quien comprometa ese contenedor podría borrar las copias de B2.
* **Los dos repositorios usan la misma contraseña de Restic**, para simplificar.
* **El timer va en UTC**: las 04:00 del timer son las 05:00 en Barcelona.

***

## <mark style="color:$warning;">**Problemas encontrados**</mark>

| Problema                                                                        | Causa                                                                                                                                                 | Solución                                                                                                                                                                |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Google: _Acceso bloqueado, error 403 rate\_limit\_exceeded_ al autorizar rclone | La aplicación de Google que comparten todos los usuarios de rclone está limitada                                                                      | Descartar Google Drive y usar Backblaze B2, que no usa OAuth                                                                                                            |
| `b2_authorize_account: 401` al crear el repositorio                             | El keyID empezaba con un carácter invisible (`^V`) por pegar con Ctrl+V en la consola                                                                 | Comprobar las longitudes sin mostrar la clave (`echo ${#B2_ACCOUNT_ID} ${#B2_ACCOUNT_KEY}`, deben salir 25 y 31), limpiar el ID y pegar con clic derecho o Ctrl+Shift+V |
| `Exec format error` (`status=203/EXEC`) al arrancar el servicio                 | El script empezaba con una línea vacía y el `#!/bin/bash` quedó en la línea 2. A mano funciona porque la shell lo ejecuta igualmente, pero systemd no | `sed -i '1d'` para borrar la línea vacía y comprobar con `head -1 \| cat -A` que empieza por `#!/bin/bash$`                                                             |
| El snapshot `segunda` desaparece al ejecutar el script                          | `--keep-daily 7` conserva un solo snapshot por día                                                                                                    | Es lo esperado: con una copia diaria no pasa                                                                                                                            |
| Tras restaurar salen "32 changed" en la siguiente copia                         | La restauración cambió la fecha de modificación de los ficheros, no su contenido                                                                      | Es normal: solo se guardan unos 3 KiB nuevos                                                                                                                            |

{% hint style="info" %}
**CAPTURA PENDIENTE** — `20-systemd-fallo-start`: el error al arrancar el servicio.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `21-systemd-journal-exec-format`: `journalctl` con `Exec format error`.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — `22-shebang-linea-vacia`: la primera línea del script vacía (`head -1 | cat -A` muestra solo `$`).
{% endhint %}
