---
description: >-
  Instalación y configuración de nginx y PHP-FPM en ct-web, con las URLs
  limpias, las cabeceras de seguridad y el endurecimiento de PHP.
---

# nginx y PHP-FPM

nginx recibe las peticiones y sirve los archivos estáticos (CSS, JS, imágenes). Cuando la petición es de un `.php`, se la pasa a **PHP-FPM**, que ejecuta el código y devuelve el HTML. Los dos hablan por un socket local, sin salir a la red.

## <mark style="color:$warning;">**Instalación**</mark>

```bash
apt update
apt install -y nginx php8.4-fpm php8.4-mysql php8.4-mbstring
systemctl status nginx php8.4-fpm --no-pager
```

* `php8.4-mysql` es el driver para hablar con MariaDB.
* `php8.4-mbstring` hace falta para validar la longitud de los textos en los formularios. Si falta, el formulario de contacto y el panel dan error.

<figure><img src="../../../../.gitbook/assets/04-nginx-config.png" alt=""><figcaption></figcaption></figure>

## <mark style="color:$warning;">**El sitio de nginx**</mark>

El sitio sirve solo `public/`, tiene página 404 propia y limita las peticiones a los formularios. Estas son las partes importantes:

```nginx
root /var/www/honeynet.lan/public;
error_page 404 /404.php;

# URLs limpias: /planes se sirve con planes.php
location / {
    try_files $uri $uri/ @sinphp;
}

location @sinphp {
    rewrite ^(.*)$ $1.php last;
}

location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    limit_req zone=formularios burst=5 nodelay;
    limit_req_status 429;
}
```

### <mark style="color:$warning;">**URLs limpias: la trampa del try\_files**</mark>

Lo natural sería `try_files $uri $uri.php $uri/ =404`, pero **es un error grave**: nginx solo hace una redirección interna (y deja que PHP-FPM ejecute el archivo) con el **último** parámetro. Los anteriores los sirve como archivo normal, así que `/sectores` devolvía el **código fuente** de `sectores.php` como texto.

La solución es dejar `$uri.php` para una reescritura: `@sinphp` añade `.php` y vuelve a evaluar la petición con `last`, y entonces sí entra en `location ~ \.php$`.

## <mark style="color:$warning;">**Cabeceras de seguridad**</mark>

Se guardan en un fragmento reutilizable, `seguridad-web.conf`, dentro de la carpeta `snippets` de nginx:

| Cabecera                          | Para qué                                                                               |
| --------------------------------- | -------------------------------------------------------------------------------------- |
| `Content-Security-Policy`         | Solo se carga contenido de la propia web: sin scripts ni estilos incrustados, sin CDNs |
| `X-Frame-Options: SAMEORIGIN`     | Nadie puede meter la web en un iframe ajeno (clickjacking)                             |
| `X-Content-Type-Options: nosniff` | El navegador no adivina tipos de archivo                                               |
| `Referrer-Policy`                 | No se filtra la URL completa a otros sitios                                            |
| `Permissions-Policy`              | Cámara, micrófono y geolocalización desactivados                                       |

{% hint style="warning" %}
`add_header` **no se hereda** dentro de un `location` que defina el suyo, así que el fragmento se incluye también en el `location` de `/assets/`.
{% endhint %}

## <mark style="color:$warning;">**Límite de peticiones**</mark>

El archivo `limites.conf` (carpeta `conf.d` de nginx) define una zona, `formularios`, que cuenta **solo los POST** por dirección IP y deja 10 por minuto. Se aplica a las peticiones PHP, así que protege al formulario de contacto y al login del admin. Pasados los 10, nginx responde `429`.

## <mark style="color:$warning;">**Endurecimiento de PHP-FPM**</mark>

El archivo `90-honeynet.ini` va en la carpeta `conf.d` de PHP-FPM 8.4 y hace tres cosas:

* **`expose_php = Off`:** la respuesta ya no dice qué versión de PHP hay.
* **`open_basedir`:** PHP solo puede leer la carpeta de la web, los temporales y las sesiones. Si alguien lograra ejecutar código, no vería el resto del contenedor.
* **`disable_functions`:** desactiva las funciones que sirven para ejecutar comandos del sistema.

## <mark style="color:$warning;">**Aplicar la configuración**</mark>

Los cuatro archivos van en el paquete `deploy/` del proyecto. Cada uno se copia a su carpeta de nginx (`sites-available`, `snippets` y `conf.d`) o de PHP-FPM (`conf.d`), y se valida antes de recargar. Para no repetir la ruta larga se guarda en una variable la carpeta de configuración del sistema, que es la que cuelga de la raíz y empieza por `e`:

```bash
C=$(ls -d /e* | head -n 1)
cp honeynet.lan $C/nginx/sites-available/honeynet.lan
cp seguridad-web.conf $C/nginx/snippets/
cp limites.conf $C/nginx/conf.d/
cp 90-honeynet.ini $C/php/8.4/fpm/conf.d/
nginx -t && systemctl reload nginx
systemctl restart php8.4-fpm
```

<figure><img src="../../../../.gitbook/assets/04-nginx-config (1).png" alt=""><figcaption></figcaption></figure>



{% hint style="warning" %}
Si nginx da error `duplicate default server`, es que ya hay otro sitio con `default_server` en `sites-enabled`. Se deja solo uno.
{% endhint %}

## <mark style="color:$warning;">**Verificación**</mark>

Desde el propio contenedor se comprueba que la página de inicio responde `200` y que una ruta que no existe responde `404`. Se abre cada una en el navegador o se prueba con el cliente de línea de comandos de la propia web.

<figure><img src="../../../../.gitbook/assets/04-rutas-y-cabeceras (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/04-versiones-servicios.png" alt=""><figcaption></figcaption></figure>

