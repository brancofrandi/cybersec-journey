# Sesión 14 — Sábado de fricción: triage y priorización con criterios

**Mes 7-8 (SIEM) · Semana 4 (MITRE ATT&CK) · Sábado, sesión del 19 al 21/11**

## Objetivo

Repasar con versión corta (un par de preguntas que ya salen y dos puntos de fricción) lo que no salió solo en la semana: el triage completo con decisión y la priorización con criterios nombrados.

## 1. Repaso de arranque: qué dice un nivel 5

- **Qué dice:** la regla lo clasifica como un error causado por un usuario, de poca relevancia por sí solo.
- **Qué no dice:** si el usuario es auténtico o si alguien tomó control de esa cuenta con intenciones maliciosas. Una regla juzga un evento suelto, no quién está detrás de la cuenta.

## 2. Triage de una alerta de nivel bajo

Caso (valores inventados): `Successful sudo to ROOT executed` (T1548.003, nivel 3) en `wazuh-agent`, con `full_log`: `branco : TTY=/dev/tty1 ; PWD=/home/branco ; USER=root ; COMMAND=/usr/bin/apt update`, a las 19:10, con el laboratorio encendido.

- **Verificado:** `sudo` exitoso del usuario `branco`, con el comando `apt update` (actualiza el índice de paquetes), en un horario de uso habitual del sistema.
- **Conclusión probable:** actividad rutinaria y esperable. (Ajuste: se habla de la actividad, no de las intenciones: la intención no se ve en el log.)
- **Qué falta:** movimientos anteriores y posteriores a esa acción y el origen de la conexión de la cuenta.
- **Decisión:** cerrar con observación. Se pasa a investigar si aparece un log desde un origen extraño o en horarios distintos al uso rutinario del equipo.
- La decisión necesitó dos devoluciones: "monitoreo eventual" se llevó a una de las tres opciones (cerrar con observación, investigar o escalar), y "alguna anomalía" se reemplazó por señales concretas (origen y horario).
- Las tres partes (verificado, conclusión, qué falta) salieron completas a la primera.

## 3. Priorización con dos criterios (caso inventado de una pyme)

- **P:** `Multiple authentication failures` (T1110, nivel 10): 60 fallos en 4 minutos desde una IP externa contra la VPN, y después un `Accepted password` de `rmendez` desde esa misma IP.
- **Q:** `New user added` (T1136, nivel 8): `admin` crea un usuario en un equipo de pruebas del área de sistemas a las 11:20, en horario laboral.
- **R:** `Login session opened` (T1078, nivel 3): `contabilidad` inicia sesión en el servidor de archivos a las 03:40, desde la red interna.
- **Orden:** 1.º P, 2.º R, 3.º Q. No se siguió el nivel (R tiene el nivel más bajo y quedó segunda).
- **Criterio 1:** inicio de sesión en circunstancias sospechosas (P sí, R sí, Q no). La primera versión era "acción" y valía sí en las tres alertas, así que no ordenaba nada.
- **Criterio 2:** IP desconocida o extraña (P sí, R no). Se encontró con una pista del tutor (qué hay en P que no hay en R).
- **Aclaración:** el orden estaba escrito implícitamente en el orden de las líneas y el tutor lo leyó como faltante. Conviene escribirlo explícito ("1.º, 2.º, 3.º").

## 4. Errores propios y aprendizajes

- Un criterio que vale igual en todas las alertas no ordena nada. Control antes de enviar: mirar la fila de valores de cada criterio; si es igual en todas las alertas, se descarta.
- Las frases vagas ("alguna anomalía en los movimientos rutinarios") no dicen qué mirar: se reemplazan por señales observables en un log.
- La decisión del triage se elige entre las tres opciones, no se inventa una etiqueta nueva.

## Pendientes

- Domingo: GitHub al día y los cinco criterios para pasar a la Semana 5 (el 4 y el 5 son los que siguen parciales), con la repriorización con un caso nuevo.
- Estudiar la sección B de las hojas de definiciones del 13/11, del Viernes integradora y del reloj; me avisa cuando las tenga y las evaluamos.
- Comprobar que las dos VMs digan `System clock synchronized: yes` tras un reinicio.
- Entender la inconsistencia `/dev/tty1` vs `/dev/pts/0` de la alerta del usuario nuevo.
- Verificar el origen de la conexión de la alerta T1078 de la sesión 10.
- Habilitar el portapapeles compartido de VirtualBox (Guest Additions).
- Verificar la beca de Coursera para los otros 8 cursos y la fecha exacta de vencimiento del acceso.
- Curso de Google a ritmo libre; al cerrar el módulo 3, tres ideas de memoria.
