# Sesión 12 — Integradora: niveles de Wazuh, correlación de logs y triage de tres alertas

**Mes 7-8 (SIEM) · Semana 4 (MITRE ATT&CK) · Viernes integradora · Sesión del 15 al 16/11**

## Objetivo

Reunir tres alertas distintas del laboratorio, verificar su técnica y táctica en el sitio oficial de ATT&CK, hacerles triage con datos reales y priorizar con criterios nombrados.

## 1. Niveles de alerta de Wazuh

- El nivel (0 a 15) es el juicio de una **regla** sobre **un evento**. No es una prueba ni reemplaza el triage, y no es lo mismo que el CVSS de Nessus.
- Niveles vistos: 3 = éxito esperado (login válido, `Successful sudo to ROOT`); 5 = error causado por un usuario, de poca relevancia por sí solo (contraseña mal escrita); 10 = errores repetidos del usuario. Fuente: tabla "Rules classification" de la documentación de Wazuh (resumen extraído; la tabla completa se verifica en la página).
- Respuesta mía: el nivel 5 dice que la regla lo clasifica como error de usuario; **no** dice si es un ataque. Eso lo decide el análisis.

## 2. Repaso de arranque (ficha del 13/11)

- Credential Access vs escalada: el objetivo del paso "adivinar una contraseña" es conseguir la credencial; escalar es obtener más permisos de los que ya se tienen. Hizo falta una segunda vuelta para formularlo con precisión.
- Dos casos con verificaciones distintas: fallos desde una IP (acceso exitoso desde esa u otras IPs, frecuencia de tipeo, usuarios probados) y sesión de root de un usuario común (horario y comandos). Salió bien tras una devolución.
- Un caso propio con dos criterios: acceso (sí / no se sabe) y horario (extralaboral / habitual). Cumplió, tras corregir el formato.

## 3. Tres alertas del laboratorio

Alerta nueva: `adduser usuario_prueba` en la VM `wazuh-agent`, con la predicción previa Stealth y nivel 5.

| Alerta | Nivel | Técnica y táctica (Wazuh) | Verificado en attack.mitre.org |
|---|---|---|---|
| New user added to the system | 8 (en la sesión se anotó 5; el JSON dice 8) | T1136 Create Account, Persistence | Técnica con sub-técnicas .001, .002 y .003; táctica Persistence |
| Successful sudo to ROOT executed | 3 | T1548.003, Privilege Escalation y Defense Evasion | Sub-técnica de T1548 (Sudo and Sudo Caching); en el sitio, solo Privilege Escalation |
| password check failed | 5 | T1110.001, Credential Access | Brute Force: Password Guessing (verificado el 13/11) |

- Predicción: Stealth falló; la táctica real es Persistence (el usuario no estaba oculto). La predicción de nivel 5 también falló: el JSON de la alerta muestra `rule.level: 8` (regla 5902). Los valores se copian del JSON, no de memoria.
- Wazuh mostró un mapeo viejo en T1548.003 (Defense Evasion que el sitio ya no lista para esa técnica), igual que con T1078.

## 4. Correlación: quién creó el usuario

- `full_log` de `useradd`: `new user: name=usuario_prueba, UID=1001, GID=1001, ... from=/dev/pts/0`; `dstuser: usuario_prueba`; `srcuser` vacío. La línea dice qué se creó, no quién lo hizo.
- `full_log` de `sudo` menos de un segundo antes: `branco : TTY=/dev/tty1 ; PWD=/home/branco ; USER=root ; COMMAND=/usr/sbin/adduser usuario_prueba`. Correlacionando las dos alertas se responde quién (cuenta `branco`), con qué permisos (root) y con qué comando.
- Dato que no cierra: `sudo` registra `TTY=/dev/tty1` y `useradd` registra `from=/dev/pts/0`. No se resolvió.
- Lo verificado es la **cuenta**, no la intención ni la persona. El mismo log aparecería si alguien usara la cuenta `branco`. Que fue una acción propia se sabe por ser el laboratorio.

## 5. Triage de las alertas

- **Usuario nuevo (T1136):** coincide con la acción propia por hora y nombre; se verificó cuenta, permisos y comando; falta lo que el log no muestra (quién está detrás de la cuenta). Cerrado como esperable en un entorno controlado.
- **Contraseña fallida (T1110.001):** un único fallo seguido, 7 segundos después, de un `sudo` exitoso del mismo usuario: patrón de tipeo, coherente con el nivel 5. Decisión: cerrar con observación. Señales para pasar a investigar: actividad fuera de horario, orígenes remotos, varios fallos seguidos.
- Errores del triage: afirmar de más ("se puede concluir que fue a propósito"), usar la falta de certeza sobre la intención como razón para investigar, y dejar vacía la parte de "conclusión probable".

## 6. Priorización con un caso mío (valores inventados, de una pyme)

- X: `soporte2` creado en el servidor de archivos a las 02:40 con `sudo` desde la cuenta `jperez`, que está de vacaciones (T1136, nivel 5).
- Y: 40 fallos de autenticación en 5 minutos desde una IP externa contra el servidor web público, sin éxito (T1110, nivel 10).
- Z: `admin` ejecuta `apt update` a las 10:15 desde la red interna (T1548.003, nivel 3).
- Orden: X, Y, Z. No se siguió el nivel (Y tenía 10 y X tenía 5).
- Criterios: *acción realizada* (X sí, Y no, Z sí) y *usuario en contexto* (cuenta de alguien ausente, sin usuario, admin habitual).
- Contenido sin ayuda; la forma (nombrar criterios con valor en cada alerta) necesitó cuatro vueltas. Se vuelve a probar el domingo.

## 7. Errores propios y aprendizajes

- Tipeo repetido pese al aviso: "Decesión", "a drede", "destacas", "ni fuese", "loing".
- Responder con descripciones cuando se pedían criterios con valores.
- Predecir la táctica por una palabra de un ejemplo anterior ("camuflado") en lugar de por el objetivo del paso.

## Pendientes

- Borrar el usuario de prueba en la VM: `sudo deluser --remove-home usuario_prueba`.
- Sábado: bloque de fricción. Domingo: GitHub al día y los cinco criterios para pasar a la Semana 5, con la repriorización con un caso mío.
- Estudiar la sección B de la hoja de definiciones del 13/11 y la de hoy.
- Sincronizar la hora y la zona horaria de Kali y de la VM del agente. Del JSON: el servidor generó la alerta (22:06:37 UTC) 6 min 22 s antes de la hora del evento según el agente (22:12:59 UTC), y Kali muestra `-0500` mientras Argentina es `-0300`. Es una inferencia a verificar con `date` y `timedatectl` en las dos VMs.
- Verificar el origen de la conexión de la alerta T1078 de la sesión 10.
- Entender la inconsistencia `/dev/tty1` vs `/dev/pts/0`.
- Reactivar el curso de Google (máximo una hora por día).
