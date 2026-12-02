---
description: >-
  Resumen de la Fase 4: la VM de honeypots en la DMZ con Cowrie, Dionaea y DVWA,
  cómo se aísla y qué se probó. Las dos páginas de detalle cuelgan de esta.
---

# Fase 4: Honeypots

## <mark style="color:$warning;">**Objetivo**</mark>

Montar la parte de **señuelos** del proyecto: una VM en la DMZ con tres honeypots en Docker (Cowrie, Dionaea y DVWA), que se puedan atacar sin que el atacante llegue a ninguna otra red, y comprobar que **registran** lo que les hacen.

La Fase 4 se hizo en una sola jornada, paso a paso, y queda cerrada y verificada.

## <mark style="color:$warning;">**Qué hay dentro de esta fase**</mark>

| Página                                | Qué explica                                                                                                                                                                                                                                           |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Honeypots en la DMZ**               | Construcción de la VM y de los honeypots: la VM `vm-honeypots`, la IP fija, el internet temporal para instalar, Docker, las imágenes, el cierre de internet y el `docker-compose.yml`, con los comandos de cada paso (pasos 1 a 7 y prueba en local). |
| **Reglas y pruebas de los honeypots** | Aislamiento y comprobación: las reglas de pfSense para la DMZ y la VLAN del atacante, Suricata en la DMZ, las pruebas de ataque desde `vm-cliente`, lo que queda registrado, las limitaciones y los problemas encontrados (pasos 8 a 10).             |

## <mark style="color:$warning;">**Resumen de lo que se hizo**</mark>

| #  | Paso                                                                                          | Resultado                                                                       |
| -- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1  | VM `vm-honeypots` (ID 310), clon de la plantilla, con una sola tarjeta en la VLAN 10          | VM con 1 GiB de RAM y 10 GiB de disco                                           |
| 2  | IP fija `10.0.10.10/24` y DNS                                                                 | La VLAN 10 funciona: pfSense aparece en la tabla de vecinos con su MAC          |
| 3  | Regla temporal de pfSense para instalar (solo hacia internet, solo 53, 80 y 443)              | `apt update` descarga sin errores                                               |
| 4  | Docker 26.1.5 y Compose 2.26.1                                                                | `hello-world` funciona                                                          |
| 5  | Imágenes de Cowrie, Dionaea y DVWA                                                            | Unos 1,2 GB descargados                                                         |
| 6  | Borrar la regla temporal                                                                      | La DMZ vuelve a quedar sin salida: `curl` y `ping` fallan                       |
| 7  | `docker-compose.yml` con tres redes Docker, límites de memoria y volúmenes para los registros | Los tres contenedores en marcha; 552 MiB usados y 414 MiB libres                |
| 8  | Reglas de pfSense: ATK entra solo a los puertos de los honeypots, la DMZ no inicia nada       | Los tres `ping` de la DMZ hacia dentro pierden el 100 %                         |
| 9  | Suricata en la DMZ en modo solo avisar                                                        | pfSense al 31 % de memoria                                                      |
| 10 | Ataques desde `vm-cliente` con una regla temporal                                             | Cowrie, Dionaea y Suricata registran el ataque; la regla se borra y se verifica |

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

## <mark style="color:$warning;">**Qué se comprobó**</mark>

Desde `vm-cliente`, con una regla temporal que después se borró, se atacaron los honeypots y el mismo ataque quedó registrado en tres sitios:

* **Cowrie:** guarda cada sesión y comando con la **IP real del atacante**, y no la de Docker.
* **Dionaea:** registra las conexiones en su log y en su base de datos.
* **Suricata:** avisa en la interfaz DMZ (`ET SCAN Possible Nmap User-Agent Observed`).

También se verificó que, con la regla temporal borrada, `vm-cliente` ya no llega a la DMZ y que la DMZ no llega a ninguna red interna.

## <mark style="color:$warning;">**Pendiente de la fase**</mark>

* Ajustar los permisos de las carpetas de datos (hoy provisionales, 777) al usuario de Cowrie (999) y al de Dionaea (1000).
* Repetir las pruebas desde Kali cuando esté el PC 2 (Fase 5).
* Añadir la regla de la DMZ para enviar los registros a Wazuh por los puertos 1514 y 1515 (Fase 5).
* Revisar si Cowrie es reconocible como señuelo cuando haya tráfico real (Fase 7).
