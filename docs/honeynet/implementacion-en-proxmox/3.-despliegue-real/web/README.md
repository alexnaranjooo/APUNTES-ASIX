---
description: >-
  La web de HoneyNet en ct-web: nginx, PHP-FPM, base de datos por procedimientos
  almacenados y zona de administración.
---

# Web

La web de la empresa (`honeynet.lan`) vive en el contenedor `ct-web` (10.0.60.10, VLAN 60). Es la parte que ve el cliente: presenta el servicio, enseña los planes y recoge los mensajes de contacto. Además tiene una zona privada (`/admin`) desde la que se gestionan mensajes, planes y usuarios.

## <mark style="color:$warning;">**Cómo encaja**</mark>

| Pieza        | Dónde                         | Qué hace                                                     |
| ------------ | ----------------------------- | ------------------------------------------------------------ |
| nginx 1.26   | `ct-web`                      | Sirve solo la carpeta `public/` y manda los `.php` a PHP-FPM |
| PHP 8.4-FPM  | `ct-web`                      | Ejecuta la web. No tiene acceso a nada fuera de su carpeta   |
| MariaDB 11.8 | `ct-db` (10.0.20.11, VLAN 20) | Guarda planes, sectores, mensajes y administradores          |
| pfSense      | red                           | Solo deja pasar de `ct-web` a `ct-db` por el puerto 3306     |

La web **nunca escribe SQL**: solo llama a procedimientos almacenados con consultas preparadas. Usa dos usuarios de base de datos distintos: `web_app` para la zona pública y `web_admin` para el panel, y ninguno puede hacer nada que no sea ejecutar esos procedimientos (el de administración, además, lee tres vistas).

## <mark style="color:$warning;">**Zona pública y zona de administración**</mark>

* **Pública:** Inicio, Sobre nosotros, Sectores, Planes y Contacto. La portada empieza con un vídeo de presentación (opcional) y lleva un panel de ataques de demostración.
* **Administración (`/admin`):** resumen, mensajes de contacto, planes y sectores, usuarios y ataques capturados. El panel de ataques mostrará Grafana dentro de la web cuando esté montado (Fase 5).

## <mark style="color:$warning;">**Qué se documenta aquí**</mark>

1. Estructura de carpetas y cómo se pasan los archivos a `ct-web`.
2. nginx y PHP-FPM, con el endurecimiento aplicado.
3. Carga de datos, primer administrador y pruebas.
4. Cómo se actualiza la web.
5. Problemas que salieron y cómo se resolvieron.
