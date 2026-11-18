# Sesión 13 — Sincronización de relojes del laboratorio con chrony

**Mes 7-8 (SIEM) · Semana 4 (MITRE ATT&CK) · Sesión del 17 al 18/11**

## Objetivo

Resolver el desfase de horarios entre Kali (servidor Wazuh) y la VM `wazuh-agent`, que se había detectado en el JSON de la alerta "New user added", y entender por qué importa la sincronización de relojes en un SIEM.

## 1. Por qué importa

- Respuesta propia: el desfase rompe la correlación de hechos. Consecuencia concreta: si se invierte el orden de los eventos, una serie de fallos seguida de un éxito (posible fuerza bruta que funcionó) puede leerse como un éxito seguido de fallos, y un ataque parecer un error de tipeo.
- Dato del caso: en el JSON, la alerta del servidor (22:06:37 UTC) aparecía 6 min 22 s antes de la hora del evento según el agente (22:12:59 UTC).

## 2. Diagnóstico

- Zona horaria vs reloj: Kali estaba en `America/New_York` (`-0500`), el agente en UTC y Argentina es `-0300`. Las 2 horas que se veían eran de zona horaria; aparte había un desfase real de reloj.
- `timedatectl` en las dos VMs: `System clock synchronized: no`. En Kali el servicio NTP estaba inactivo; en el agente, `chrony` estaba activo pero nunca se había sincronizado (`Reference ID 00000000`, `Stratum 0`, `Leap status: Not synchronised`).
- El `ping 8.8.8.8` desde el agente dio `Network is unreachable`: la VM no tiene salida a internet, por diseño del laboratorio.

## 3. Solución (camino B: Kali como servidor de hora)

- Kali: `sudo timedatectl set-timezone America/Argentina/Buenos_Aires`; se instaló `chrony` (reemplaza a `systemd-timesyncd`) y se agregó `allow 192.168.100.0/24` a `/etc/chrony/chrony.conf`. Kali quedó sincronizada con servidores de internet (estrato 3).
- Agente: zona horaria en Buenos Aires y archivo `/etc/chrony/sources.d/lab.sources` con `server 192.168.100.10 iburst`.
- Error de ejecución: en un primer intento los comandos del agente se ejecutaron en Kali (se apuntó Kali a sí misma). Se detectó por el prompt y por el `ping` de 0,069 ms, y se borró el archivo.

## 4. El agente no se sincronizaba

- `chronyc sources` mostraba `^- 192.168.100.10` con `Reach 377`: la red funcionaba pero la fuente no se usaba.
- `sudo chronyc selectdata` mostraba la letra **W** (fuente utilizable que espera a otras). `chronyc sourcestats` mostró 15 mediciones y desviación de 4,5 ms: Kali era una fuente sana.
- Hipótesis descartada: `minsources` (no estaba en la configuración).
- Causa: los servidores de Ubuntu del agente se definen con `nts` y `prefer`, y el modo por defecto `authselectmode mix` da a las fuentes autenticadas las opciones `require` y `trust`: una fuente sin autenticar solo se usa si coincide con ellas. Como no tienen internet, Kali esperaba indefinidamente (fuente: documentación oficial de chrony 4.8; parte leída como resumen).
- Corrección: `/etc/chrony/conf.d/lab.conf` con `authselectmode ignore` y reinicio de `chrony`. Válido en un laboratorio cerrado donde Kali es la única fuente.

## 5. Resultado verificado

- Agente: `^* 192.168.100.10`, `Reference ID C0A8640A` (192.168.100.10), `Stratum 4`, `Leap status: Normal`, desfase de 166 µs.
- `date -u` en las dos VMs con un segundo de diferencia, que se explica por correr los comandos con segundos de distancia.
- Dato aparte: `Frequency: 503.999 ppm fast` en Kali: el reloj de la VM corre más rápido que el real, por eso el desfase variaba entre sesiones.

## 6. Errores propios y aprendizajes

- Ejecutar comandos en la máquina equivocada.
- Tipeo: `usuario-prueba` por `usuario_prueba`, `labs.sources` por `lab.sources`, `chronic` por `chronyc`.
- Reportar "todavía no" sin pegar la salida.
- Una explicación inicial que mezcló zona horaria con reloj.
- Una hipótesis (`minsources`) se descartó con datos: una hipótesis se declara y se verifica.

## Pendientes

- Verificar que las dos VMs digan `System clock synchronized: yes` después de un reinicio.
- Habilitar el portapapeles compartido de VirtualBox (requiere Guest Additions) para poder copiar y pegar en Ubuntu.
- Repaso de la ficha del Viernes: nivel 5, verificado vs sabido, criterios con nombre y valor.
- Sábado: bloque de fricción. Domingo: GitHub al día y los cinco criterios para pasar a la Semana 5, con la repriorización con un caso mío.
- Entender la inconsistencia `/dev/tty1` vs `/dev/pts/0` de la alerta del usuario nuevo.
- Verificar el origen de la conexión de la alerta T1078 de la sesión 10.
- Reactivar el curso de Google (máximo una hora por día).
