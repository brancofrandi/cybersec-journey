# Sesión 16 — Windows Event Logs: 4624, 4625 y método de reporte

**Mes 7-8 (SIEM) · Semana 5 (Windows Event Logs) · Lunes, sesión del 28/11**

## Objetivo

Leer un evento de inicio de sesión de Windows y distinguir los Event IDs 4624, 4625 y 4648. Aplicar la lectura a un caso con eventos de ejemplo (valores inventados), sin VM de Windows todavía. Además: repaso de Defense Impairment y repetición del criterio 5 (priorización) de la Semana 4.

## 1. Repaso de arranque y repetición del criterio 5

- **Repaso:** modificar las reglas del firewall para permitir una conexión propia es Defense Impairment, porque el firewall es una herramienta de defensa y la acción lo modifica.
- **Criterio 5 (caso nuevo, X: 45 fallos externos contra la VPN, Y: `admin` detiene el agente a las 23:50, Z: usuario nuevo creado por una cuenta presente en horario laboral):** los valores y los criterios salieron bien a la primera (acción confirmada dentro del sistema; contexto anómalo). Hicieron falta dos devoluciones porque el orden contradecía la regla: primero el orden no seguía la regla escrita, y después se cambió la regla en vez de corregir el orden. Resultado final coherente: Y, X, Z. Queda como cumplido con ayuda por segunda vez; se mide de nuevo al final de la Semana 5.
- **Control que se incorpora:** aplicar la regla paso a paso a los valores de la tabla antes de enviar, y comprobar que da el orden escrito.

## 2. Conceptos de la sesión

- **4625** (An account failed to log on): equivale a `Failed password` en Linux. Status y SubStatus dan el motivo: `0xC000006A` es contraseña incorrecta para una cuenta que existe; `0xC0000064` es usuario inexistente.
- **4624** (An account was successfully logged on): equivale a `Accepted password`.
- **Logon Type:** 2 interactivo, 3 red, 10 escritorio remoto (RDP).
- **4648** (logon con credenciales explícitas): se explicó, pero se practica el Martes.
- Mapeo a ATT&CK: serie de 4625 apunta a T1110 (T1110.001 si es una cuenta con contraseñas adivinadas); un 4624 con cuenta válida, a T1078. Los ID se verifican en attack.mitre.org.

## 3. Práctica guiada

- **Evento 1 (4625, tipo 10, cuenta `sqlsvc`, IP `198.51.100.77`, SubStatus `0xC000006A`):** lectura sin interpretar. Salió bien: cuenta, escritorio remoto, IP, contraseña incorrecta. Matiz agregado: el SubStatus también dice que la cuenta existe.
- **El mismo evento 52 veces en 4 minutos:** sospecha de intento de fuerza bruta, y buscar un 4624 para saber si funcionó. La sospecha se sostuvo con datos observables (muchos intentos, poco tiempo, mismo origen, anormal para un tipeo humano).
- **Qué tiene que coincidir en el 4624:** la cuenta, el tipo de acceso (escritorio remoto) y el origen. Primero se nombró solo la IP y se afirmó "coinciden" sin tener ese dato en el caso.
- **Qué mirar si no hay un 4624 desde esa IP:** se trabajó con una plantilla guiada. Resultado: buscar un 4624 de `sqlsvc` desde un origen distinto de la IP conocida, o fuera del horario habitual de esa cuenta.
- **Conclusión:** "esa búsqueda, en esas condiciones, no encontró evidencia de un éxito". Estado del caso: intento de fuerza bruta sin éxito confirmado, en observación.

## 4. Método de reporte (6 preguntas)

Se entregó una hoja con el método: (1) qué se observa; (2) con qué evidencia; (3) qué dice y qué no dice; (4) qué se interpreta, en lenguaje de grado; (5) qué se verificó y qué falta; (6) qué se decide y qué se recomienda. Incluye reglas de redacción (decir "es consistente con" y "no se encontró evidencia"; evitar "hubo un ataque", "descartado", "horario extraño"), un control antes de enviar, el modelo resuelto del caso de hoy y una plantilla en blanco.

## 5. Errores propios y aprendizajes

- Afirmar un dato que no estaba en el caso ("coinciden"): si falta, se escribe "habría que comprobar".
- Contar "origen" e "IP" como dos campos distintos.
- Conclusiones más fuertes que el dato ("el sistema está en peligro", "descartar el compromiso").
- Responder con una medida de prevención cuando se pedía qué verificar.
- Traer una respuesta de otro caso sin comprobar si aplica.
- Una cuenta mal tipeada (`sqlcvs`).

## Pendientes

- Martes: profundización con el 4648 y práctica con una secuencia de eventos 4625/4624/4648.
- Estudiar la sección B de la hoja de definiciones de hoy y la de los días anteriores; me avisa cuando las tenga y las evaluamos.
- Definir la RAM de la VM de Windows antes de la práctica (host de 8 GB, máximo dos VMs a la vez).
- Verificar en attack.mitre.org dónde cae cada sub-técnica de Indicator Removal.
- Comprobar que las dos VMs digan `System clock synchronized: yes` tras un reinicio.
- Entender la inconsistencia `/dev/tty1` vs `/dev/pts/0` de la alerta del usuario nuevo.
- Verificar el origen de la conexión de la alerta T1078 de la sesión 10.
- Habilitar el portapapeles compartido de VirtualBox (Guest Additions).
- Curso de Google a ritmo libre; al cerrar el módulo 3, tres ideas de memoria.
