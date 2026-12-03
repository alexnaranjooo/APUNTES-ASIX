---
description: >-
  Cómo se actualizan archivos de la web en ct-web y qué se hizo para las
  animaciones sin romper la política de seguridad.
---

# Actualizar la web

Cuando se cambia algo, no hace falta volver a subir toda la web: se empaquetan solo los archivos modificados, respetando sus rutas dentro de `honeynet.lan/`, y se descomprimen encima. Como `config/db.php` no va en el zip, nunca se pisa.

## <mark style="color:$warning;">**Proceso**</mark>

Tras llegar el zip a `ct-web` (mismos pasos `scp` y `pct push` que la primera vez):

```bash
unzip -o /root/web-animaciones-v2.zip -d /var/www/
chown -R root:www-data /var/www/honeynet.lan
chmod -R u=rwX,g=rX,o= /var/www/honeynet.lan
chmod 640 /var/www/honeynet.lan/config/db.php
systemctl restart php8.4-fpm
```

El `restart` de PHP-FPM es importante: PHP guarda el código en caché (opcache) y, sin reiniciar, puede seguir ejecutando la versión vieja.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 06-unzip-actualizacion: el `unzip -o` con los archivos actualizados.
{% endhint %}

## <mark style="color:$warning;">**El navegador y la caché**</mark>

Tras una actualización, el navegador puede seguir usando el CSS y el JS antiguos. Con el CSS viejo y el HTML nuevo, algunos elementos salieron sin estilo (un hexágono negro enorme en la portada). Para que no vuelva a pasar, cada archivo de estilos y de scripts se carga con un número de versión basado en su fecha de modificación, por ejemplo `app.css?v=1796324971`.

La función `asset()` de `layout.php` calcula ese número. Si el archivo cambia, la dirección cambia y el navegador lo descarga de nuevo. Se comprueba mirando el código fuente de la página (Ctrl+U en el navegador): el enlace a `app.css` debe llevar `?v=` y un número.

## <mark style="color:$warning;">**Animaciones sin tocar la CSP**</mark>

La política de seguridad no permite scripts ni estilos incrustados, así que todo el movimiento va en archivos propios (`app.css`, `efectos.js`, `inicio.js`), sin librerías externas:

* **Rejilla de panal interactiva** en la portada (canvas): se ilumina bajo el cursor y lanza ondas. Va limitada a unos 30 fotogramas por segundo para no cargar equipos modestos, y se pausa al salir de pantalla.
* **Radar** giratorio y panel de ataques que se mueve (los datos son simulados y lo indica una etiqueta).
* **Siluetas del logo** flotando de fondo y «ojo» del logo que late.
* **Tarjetas** con inclinación suave y foco de luz bajo el ratón.
* **Barra de progreso de lectura**, conectores animados en los pasos y destello en los botones.

Todo respeta `prefers-reduced-motion`: si la persona ha pedido menos movimiento en su sistema, las animaciones se desactivan.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 06-portada-animada: la portada con el panal iluminado y el radar.
{% endhint %}
