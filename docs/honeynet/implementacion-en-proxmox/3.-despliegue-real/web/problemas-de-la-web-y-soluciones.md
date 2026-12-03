---
description: >-
  Fallos que salieron al montar la web en ct-web, qué los causaba y cómo se
  resolvieron.
---

# Problemas de la web y soluciones

La mayoría de los fallos tuvieron una causa poco obvia. Aquí está cada uno con su síntoma, la causa y cómo se resolvió, porque son los que más tiempo hicieron perder.

| Síntoma                                                                                          | Causa                                                                                                                             | Solución                                                                                  |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `/sectores` mostraba el código PHP como texto (tipo `octet-stream`) y `/sectores.php` funcionaba | `try_files $uri $uri.php ...`: nginx solo redirige internamente con el último parámetro, y sirvió el `.php` como archivo estático | `try_files $uri $uri/ @sinphp` y un `location @sinphp` con `rewrite ^(.*)$ $1.php last;`  |
| La web mostraba el aviso de que no se podían cargar los datos aunque la base de datos respondía  | PHP-FPM tenía en caché (opcache) el `db.php` antiguo con las claves viejas                                                        | `systemctl restart php8.4-fpm` después de tocar `db.php`                                  |
| `Access denied` de `web_app` o `web_admin` desde ct-web                                          | La clave de `db.php` no coincidía con la del usuario en la base de datos                                                          | Poner la misma clave en `db.php` y en el usuario de la base de datos, y reiniciar PHP-FPM |
| Formulario de contacto y panel daban error                                                       | Faltaba la extensión `php8.4-mbstring`                                                                                            | `apt install -y php8.4-mbstring` y reiniciar PHP-FPM                                      |
| `apt install` daba 404 al instalar un paquete                                                    | Listas de paquetes antiguas                                                                                                       | `apt update` y volver a instalar                                                          |
| `nginx -t` fallaba con `duplicate default server`                                                | Dos sitios con `default_server` en `sites-enabled`                                                                                | Dejar un solo sitio y quitar el duplicado                                                 |
| `scp` fallaba con `No such file`                                                                 | Se ejecutó desde la consola de Proxmox, donde no está el zip                                                                      | Ejecutarlo desde PowerShell en el PC                                                      |
| Tildes rotas en los sectores                                                                     | El script se cargó sin juego de caracteres                                                                                        | `SET NAMES utf8mb4;` al principio del script                                              |
| Hexágono negro enorme en la portada                                                              | El navegador usaba el CSS antiguo en caché con el HTML nuevo                                                                      | Número de versión (`?v=`) en cada archivo de estilos y scripts                            |

## <mark style="color:$warning;">**Cómo ver los errores de PHP**</mark>

Por defecto PHP-FPM no escribe lo que imprime un proceso hijo, y los errores desaparecían. Se activa en la configuración del pool (`catch_workers_output = yes`), se reinicia el servicio y se mira el registro:

```bash
systemctl restart php8.4-fpm
journalctl -u php8.4-fpm --since '10 min ago' --no-pager | tail -n 20
```

El registro de errores de nginx completa la imagen cuando el fallo está antes de llegar a PHP.

## <mark style="color:$warning;">**Lecciones**</mark>

* **Probar siempre con la URL limpia y con la `.php`:** si dan resultados distintos, el problema está en nginx y no en el código.
* **Mirar el tipo de contenido** de la respuesta antes de culpar a la base de datos: un tipo raro delata que se sirve un archivo en vez de ejecutarlo.
* **Tras cambiar un archivo PHP o `db.php`, reiniciar PHP-FPM.**
* **Un cambio de CSS o JS necesita un número de versión**, o el navegador puede seguir con el archivo viejo.
