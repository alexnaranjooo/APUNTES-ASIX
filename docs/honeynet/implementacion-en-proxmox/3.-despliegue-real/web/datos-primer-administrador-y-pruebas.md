---
description: >-
  Carga de los datos de la web, creación del primer administrador y pruebas
  desde el navegador.
---

# Datos, primer administrador y pruebas

Con la web desplegada y conectada a la base de datos, quedan tres cosas: cargar el contenido real (planes, sectores y sus textos), crear la cuenta de administrador y probar todo desde un cliente de la red.

## <mark style="color:$warning;">**Cargar los datos de la web**</mark>

El script `datos_web.sql` deja en la base de datos el contenido de la maqueta: las características de cada plan y las frases de los cuatro sectores. Empieza con `SET NAMES utf8mb4`, imprescindible para que las tildes no salgan rotas.

Se copia a `ct-db` desde Proxmox y se ejecuta allí:

```bash
pct push 211 /root/datos_web.sql /root/datos_web.sql
pct enter 211
mariadb -t -u root < /root/datos_web.sql
```

Al terminar, el propio script muestra los planes con sus características y los sectores.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-datos-web: la salida del script con planes y sectores.
{% endhint %}

Después se abren `/sectores` y `/planes` en el navegador: deben salir los cuatro sectores (Pymes, Sanidad, Finanzas e Industria) y los tres planes (Esencial, Profesional y Empresa) con sus características, y no el aviso de que no se han podido cargar.

## <mark style="color:$warning;">**Crear el primer administrador**</mark>

La contraseña no se escribe nunca en un comando ni se guarda en texto. El script la pide sin mostrarla, la cifra y solo le envía a la base de datos el hash. La base de datos solo acepta hashes `argon2id` o `bcrypt`, así que un texto plano se rechaza.

```bash
php /var/www/honeynet.lan/app/bin/crear-admin.php
```

Pide usuario, email y contraseña (mínimo 12 caracteres), y la contraseña se teclea dos veces. No se ven caracteres al escribir.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-crear-admin: el script terminando con el mensaje de administrador creado (sin mostrar la contraseña).
{% endhint %}

## <mark style="color:$warning;">**Pruebas desde el navegador**</mark>

Desde `vm-cliente` se abre la web por la IP del contenedor (`https://10.0.60.10`). El certificado es autofirmado, así que el navegador pide aceptar la excepción.

| Prueba                               | Resultado esperado                                         |
| ------------------------------------ | ---------------------------------------------------------- |
| `/inicio`                            | Carga la portada con el panel de ataques y las animaciones |
| `/sectores` y `/planes`              | Salen los datos de la base de datos, no el aviso de error  |
| `/contacto` con datos de prueba      | Aviso de «Mensaje enviado» y campos vacíos                 |
| `/admin/login` con el usuario creado | Entra al panel                                             |
| Mensajes → el de prueba              | Aparece como «Nuevo»; se puede pasar a «Respondido»        |
| Planes y Usuarios                    | Salen los planes y el administrador como «Activa»          |

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-portada: la portada en el navegador de `vm-cliente`.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-contacto-enviado: el formulario con el aviso de mensaje enviado.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-admin-mensajes: el panel de mensajes con el mensaje de prueba.
{% endhint %}

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-admin-planes: la lista de planes del panel.
{% endhint %}

### <mark style="color:$warning;">**Prueba del bloqueo de cuenta**</mark>

Es la defensa que más luce en la memoria. En una ventana privada se intenta entrar 5 veces con una contraseña incorrecta contra el administrador. Un trigger de la base de datos bloquea la cuenta al quinto fallo en 15 minutos, **aunque después se escriba la contraseña buena**. Desde otra sesión, el panel de Usuarios la muestra como «Bloqueada» y tiene el botón Desbloquear.

El login nunca dice si falló el usuario o la contraseña: el mensaje es siempre el mismo, y si el usuario no existe se hace igualmente una comprobación falsa para que el tiempo de respuesta no lo delate.

{% hint style="info" %}
**CAPTURA PENDIENTE** — 05-bloqueo: el panel de Usuarios con la cuenta bloqueada y el botón Desbloquear.
{% endhint %}

## <mark style="color:$warning;">**Otras protecciones del formulario**</mark>

* **Token CSRF:** cada formulario lleva un token ligado a la sesión; sin él se rechaza.
* **Campo trampa:** un campo oculto (`sitio_web`) que un humano no ve. Si viene relleno es un robot, y se le finge un éxito sin guardar nada.
* **Anti-spam en la base de datos:** el cuarto mensaje del mismo teléfono en 10 minutos se rechaza.
* **Límite de nginx:** máximo 10 POST por minuto por IP.

## <mark style="color:$warning;">**Antes de exponer la web**</mark>

Los mensajes de prueba y cualquier administrador de prueba se borran, y se deja solo la cuenta real. La web no debe salir a internet con datos de prueba.
