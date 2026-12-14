---
description: >-
  MariaDB en ct-db: instalación, carga del script, usuario de la web con mínimo
  privilegio y pruebas con datos de ejemplo.
---

# Base de datos

En `ct-db` se instala MariaDB, que escucha solo en su IP interna, y se carga el script `honeypot_web.sql`, que crea las tablas, las vistas, los procedimientos, los triggers y los eventos. La web usa un usuario que solo puede ejecutar procedimientos (ver [Diagrama de la base de datos](../../../introduccion-al-proyecto/arquitectura-del-software/3.-diagrama-de-la-base-de-datos.md)).

<figure><img src="../../../../.gitbook/assets/11-ct-db-tablas.png" alt=""><figcaption></figcaption></figure>

## <mark style="color:$warning;">**Pruebas con datos de ejemplo**</mark>

Para comprobar que todo funciona se usa el script `pruebas_honeypot_web.sql`. Crea una base temporal, `honeypot_web_test`, con la misma estructura que la real y sus datos de ejemplo, y sobre ella inventa datos (mensajes, un administrador, intentos de login, planes nuevos) y llama a cada procedimiento y a cada trigger. También lanza a propósito los casos que deben fallar, que son los marcados con `-- error` en el script: un error en esos casos es el resultado correcto.

La base real (`honeypot_web`) y los usuarios de la web no se tocan: las pruebas cambian contraseñas, precios y administradores, y eso no se puede hacer sobre los datos de verdad.

Se ejecuta desde la consola de `ct-db`, fuera de `mysql`:

```bash
stdbuf -oL mariadb -t --force -u root < /root/pruebas_honeypot_web.sql 2>&1 | LESSCHARSET=utf-8 less -S
```

`-t` muestra los resultados en tablas, `--force` hace que siga aunque una prueba dé error a propósito y `-S` evita que se parta la línea en las tablas anchas. `2>&1` junto con `stdbuf -oL` hace que los errores salgan en su sitio, dentro de cada bloque, y `LESSCHARSET=utf-8` hace que `less` muestre bien los acentos. Se sale de `less` con `q`.

<figure><img src="../../../../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 1: zona pública**</mark>

Se llama a `sp_listar_planes` y `sp_listar_sectores`. Deben salir los planes con sus características y los sectores.

<figure><img src="../../../../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 2: función del precio anual**</mark>

Se prueba `fn_precio_anual`. Devuelve el precio anual con descuento, y vacío para el plan «a consultar».

<figure><img src="../../../../.gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 3: formulario con mensajes correctos**</mark>

Se guardan los dos mensajes y el trigger limpia los espacios sobrantes del nombre.

<figure><img src="../../../../.gitbook/assets/image (69).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 4: formulario con datos incorrectos**</mark>

Deben dar error el mensaje demasiado corto, el teléfono no válido y el plan inexistente.

<figure><img src="../../../../.gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 5: anti-spam**</mark>

Los tres primeros mensajes del mismo teléfono pasan y el cuarto se rechaza.

<figure><img src="../../../../.gitbook/assets/image (71).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 6: alta de administradores**</mark>

El admin se crea con el email normalizado. Una contraseña sin cifrar y un email falso dan error.

<figure><img src="../../../../.gitbook/assets/image (72).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 7: bloqueo del login**</mark>

Con cuatro fallos el usuario aún entra. Con el quinto la cuenta se bloquea. Al desbloquearla se puede entrar y se anota el último acceso.

<figure><img src="../../../../.gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 8: panel de administración**</mark>

Los mensajes cambian de estado y se anota quién y cuándo. Un mensaje que no existe da error. Salen las estadísticas.

<figure><img src="../../../../.gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (75).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 9: gestión de planes**</mark>

Se crea un plan, se le asocian características y se cambian los precios, con su historial. Borrar un plan, usar uno desactivado o cambiar el precio de uno que no existe dan error.

<figure><img src="../../../../.gitbook/assets/image (76).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (77).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 10: último administrador**</mark>

Desactivarlo y borrarlo dan error.

<figure><img src="../../../../.gitbook/assets/image (78).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 11: contraseñas y auditoría**</mark>

El cambio con un hash válido funciona y con texto plano da error. La auditoría lista los cambios.

<figure><img src="../../../../.gitbook/assets/image (79).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 12: mantenimiento**</mark>

Purgar con menos de 30 días da error. Con 30 días borra el mensaje archivado antiguo.

<figure><img src="../../../../.gitbook/assets/image (80).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Bloque 13: eventos y permisos**</mark>

Salen los dos eventos programados y los permisos de `web_app` y `web_admin`, que solo tienen `EXECUTE` y algún `SELECT` sobre vistas. Los permisos se leen de las tablas de privilegios de MariaDB en lugar de usar `SHOW GRANTS`, porque esa orden enseña también la huella de la contraseña del usuario.

<figure><img src="../../../../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

### <mark style="color:$warning;">**Después de las pruebas**</mark>

* **Repetirlas:** el anti-spam recuerda los teléfonos de la ejecución anterior durante 10 minutos, pero como cada ejecución parte de una base temporal nueva, se pueden repetir sin esperar ni limpiar.
* **Los datos de prueba no se quedan en la base real:** viven solo en `honeypot_web_test`. Se borra al terminar.
* **No recargar `honeypot_web.sql` sobre la base real:** borra la base y también recrea los usuarios `web_app` y `web_admin` con contraseñas de relleno, y la web dejaría de conectar.

Para borrar la base temporal y comprobar que la real sigue intacta:

```bash
mariadb -e "DROP DATABASE honeypot_web_test;"
mariadb -e "SHOW DATABASES;"
mariadb honeypot_web -e "SELECT (SELECT COUNT(*) FROM usuarios) AS usuarios, (SELECT COUNT(*) FROM mensajes_contacto) AS mensajes, (SELECT COUNT(*) FROM planes) AS planes, (SELECT COUNT(*) FROM caracteristicas) AS caracteristicas;"
```

La lista de bases no debe incluir `honeypot_web_test`, y los contadores deben ser los mismos que antes de empezar.
