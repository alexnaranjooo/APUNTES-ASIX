---
description: >-
  Resumen de la Fase 4: la VM de honeypots en la DMZ con Cowrie, Dionaea y DVWA,
  cómo se aísla y qué se probó. Las tres páginas de detalle cuelgan de esta.
---

# Honeypots

## <mark style="color:$warning;">**Objetivo**</mark>

Montar la parte de **señuelos** del proyecto: una VM en la DMZ con tres honeypots en Docker (Cowrie, Dionaea y DVWA), que se puedan atacar sin que el atacante llegue a ninguna otra red, y comprobar que **registran** lo que les hacen.

La Fase 4 se hizo en una sola jornada, paso a paso, y queda cerrada y verificada.

## <mark style="color:$warning;">**Las páginas de esta sección**</mark>

* [La VM y la red de la DMZ](la-vm-y-la-red-de-la-dmz.md): todo lo que no es Docker. La VM, su IP fija y la apertura y el cierre de internet.
* [Docker y los honeypots](docker-y-los-honeypots.md): por qué Docker dentro de una VM, la instalación, las imágenes, el `docker-compose.yml` y las pruebas en local.
* [Reglas y pruebas de los honeypots](reglas-y-pruebas-de-los-honeypots.md): las reglas de pfSense, Suricata, las pruebas de ataque, las limitaciones y los problemas encontrados.

## <mark style="color:$warning;">**Qué se despliega**</mark>

| Honeypot | Simula                                     | Puertos              |
| -------- | ------------------------------------------ | -------------------- |
| Cowrie   | Servidor SSH y Telnet falso (`srv-prod01`) | 2222 y 2223          |
| Dionaea  | FTP, SMB, SQL Server y MySQL falsos        | 21, 445, 1433 y 3306 |
| DVWA     | Aplicación web vulnerable a propósito      | 8080                 |

## <mark style="color:$warning;">**Cómo queda aislado**</mark>

Un honeypot está pensado para ser atacado y, con el tiempo, comprometido, así que el diseño parte de que la DMZ ya está en manos del atacante:

* **La DMZ no inicia conexiones** hacia ninguna otra red: una sola regla de bloqueo con registro. Las respuestas a quien les habla vuelven solas, porque pfSense recuerda el estado de cada conexión.
* **El atacante solo llega a los puertos de los honeypots** (alias `PUERTOS_HONEYPOTS`) y a nada más de la DMZ.
* **Cada honeypot vive en su propia red Docker**, para que no puedan hablar entre ellos.
* **Internet solo estuvo abierto unos minutos**, con una regla temporal lo más estrecha posible, y se cerró antes de levantar los honeypots.
* **Suricata vigila la DMZ** sin bloquear, para no expulsar a los atacantes que interesa estudiar.

## <mark style="color:$warning;">**Pendiente de la fase**</mark>

* Ajustar los permisos de las carpetas de datos (hoy provisionales, 777) al usuario de Cowrie (999) y al de Dionaea (1000).
* Repetir las pruebas desde Kali cuando esté el PC 2 (Fase 5).
* Añadir la regla de la DMZ para enviar los registros a Wazuh por los puertos 1514 y 1515 (Fase 5).
* Revisar si Cowrie es reconocible como señuelo cuando haya tráfico real (Fase 7).
