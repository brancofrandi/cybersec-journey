# Sesión 15 — Domingo: verificación de criterios de avance de la Semana 4

**Mes 7-8 (SIEM) · Semana 4 (MITRE ATT&CK) · Domingo, sesión del 23/11**

## Objetivo

Verificar en frío (sin material a mano) los cinco criterios para pasar de la Semana 4 (MITRE ATT&CK) a la Semana 5 (Windows Event Logs).

## Resultado por criterio

| # | Criterio | Estado | Observación |
|---|---|---|---|
| 1 | Táctica, técnica y sub-técnica con ejemplo propio e ID verificado | Cumplido | Ejemplo propio: keylogging, `T1056.001` (Collection y Credential Access). Distinguir técnica de herramienta necesitó una pista. |
| 2 | Stealth vs Defense Impairment con criterio y un método de cada uno | Cumplido | Criterio: la acción toca o no las herramientas de defensa. Timestomp `T1070.006` (Stealth, según el sitio de ATT&CK). La primera respuesta volvió al criterio viejo ("detectabilidad") y se corrigió con una pista. |
| 3 | Una técnica que sirve a más de una táctica, explicada | Cumplido | Keylogging: Collection vs Credential Access. La estructura de la frase la aportó el tutor; el contenido fue propio. |
| 4 | Triage de una alerta de nivel bajo | Cumplido con una devolución | Primer caso (agente desconectado a las 03:15): varias pistas, parcial. Repetición con un caso nuevo (login de `soporte` a las 02:50): cuatro partes completas y decisión elegida sin pistas. La primera versión mezcló `COMMAND` con los fallos previos; la segunda corrigió dónde se busca cada cosa y las señales de escalada. Queda por precisar la evidencia para cerrar. |
| 5 | Priorización con un caso nuevo y dos criterios que cambian | Cumplido con ayuda | Orden correcto (C, A, B) y regla escrita. Necesitó una pista (valor de C contradecía el caso) y un ejemplo del formato. |

## 1. Triage: agente desconectado (criterio 4)

Caso (valores inventados): `Wazuh agent disconnected` a las 03:15, de vuelta a los 6 minutos.

- **Verificado:** el agente se desconectó a las 03:15 y volvió solo a los 6 minutos.
- **Conclusión probable:** caída momentánea de red o reinicio; por la hora no se descarta una detención a propósito (Defense Impairment).
- **Qué falta:** buscar en el campo `COMMAND` de las alertas de `sudo` un `sudo systemctl stop wazuh-agent`, y en el log del sistema señales de reinicio o de red caída.
- **Decisión:** investigar. Escalar si aparece el `stop`; cerrar con observación si no hay `stop` y hay señal de reinicio o red caída.
- Este triage lo armó el tutor a pedido; no cuenta como respuesta propia.
- Aporte propio: escalar si aparece `sudo systemctl stop wazuh-agent` en `COMMAND`.
- Hueco: pensó que `disable` detiene el servicio. `stop` detiene ahora; `disable` solo evita el arranque en el próximo inicio.

## 1b. Repetición del criterio 4 con un caso nuevo

Caso (valores inventados, de una pyme): `sshd: authentication success` (T1078, nivel 3) en `srv-archivos` a las 02:50: `Accepted password for soporte from 10.0.0.45`. `soporte` es una cuenta de soporte técnico compartida y `10.0.0.45` es una IP interna.

- **Primera versión:** verificado y conclusión completos; decisión "investigar" válida. Errores de precisión: buscar la fuerza bruta en `COMMAND` (ese campo registra lo que se ejecutó con `sudo`, es decir, lo posterior al login; los fallos previos se buscan en otras líneas del log de autenticación); "acceso de credenciales" como cosa a buscar (nombre de táctica, no observable); "comandos con sudo" como señal de escalada (demasiado amplia para una cuenta de soporte); sin evidencia para cerrar con observación; "lunes" y "guardia nocturna" dados por hechos sin estar en los datos del caso.
- **Segunda versión (sin pistas sobre el contenido):**
  - **Antes del login:** buscar `Multiple authentication failures`.
  - **Después del login:** buscar `COMMAND`, `New user added` o un `stop`.
  - **Escalar si aparece:** `sudo useradd -m` o `sudo systemctl stop`.
  - **Cerrar con observación:** confirmar si hay una guardia nocturna.
- **Lo que quedó por precisar:** el `stop` debería nombrar el servicio (por ejemplo el agente de monitoreo); y "confirmar si hay guardia nocturna" es una verificación, no la evidencia que cierra: cerrar exige además un origen conocido como puesto de soporte, ningún fallo previo del mismo origen y comandos posteriores acordes a una tarea de soporte. Eso queda en la hoja de definiciones.

## 2. Priorización con un caso nuevo (criterio 5)

- **A:** `Wazuh agent disconnected` (nivel 3) en el servidor de la base de datos de clientes a las 03:15; vuelve a los 6 minutos.
- **B:** `Multiple authentication failures` (T1110, nivel 10): 30 fallos en 2 minutos desde la IP de una impresora interna, sin acceso exitoso.
- **C:** `New user added` (T1136, nivel 8): se crea `soporte_tmp` con `sudo` desde la cuenta de alguien de vacaciones, en el servidor de producción, a las 15:30.
- **Criterio 1, acción dentro del sistema:** A sí, B no, C sí.
- **Criterio 2, acción anómala (usuario ausente):** A no, B no, C sí.
- **Regla:** primero la que tiene dos "sí"; entre las restantes, gana la que pasó dentro del sistema.
- **Orden:** 1.º C, 2.º A, 3.º B. No se siguió el nivel (B tiene 10 y quedó última).
- **Debilidades:** el criterio 2 se definió con el dato de una sola alerta (solo describe a C) y dejó sin usar la hora de A; un "Sí" de A en "acción dentro del sistema" es discutible, porque una desconexión es un evento y no se sabe quién la causó.
- **Intentos previos:** la primera versión daba a C el valor "No" en contexto extraño, lo cual contradecía el caso; la segunda salió después de un ejemplo de formato.

## 3. Errores propios y aprendizajes

- Valor de un criterio que contradice los datos del caso: releer antes de poner el valor.
- Orden sin regla escrita.
- Criterio definido con el ejemplo de una sola alerta.
- Confundir `disable` con detener un servicio.
- Tipeo y redacción sin releer.

## Pendientes

- Semana 5: antes del contenido nuevo (Windows Event Logs), repetir el criterio 5 con un caso nuevo. El criterio 4 se retoma como repaso espaciado, incluida la evidencia para cerrar con observación.
- Estudiar la sección B de las hojas de definiciones (13/11, Viernes integradora, reloj y la de hoy); me avisa cuando las tenga y las evaluamos.
- Comprobar que las dos VMs digan `System clock synchronized: yes` tras un reinicio.
- Entender la inconsistencia `/dev/tty1` vs `/dev/pts/0` de la alerta del usuario nuevo.
- Verificar el origen de la conexión de la alerta T1078 de la sesión 10.
- Habilitar el portapapeles compartido de VirtualBox (Guest Additions).
- Curso de Google a ritmo libre; al cerrar el módulo 3, tres ideas de memoria.
- Definir cuánta RAM se asigna a la VM de Windows de la Semana 5.
