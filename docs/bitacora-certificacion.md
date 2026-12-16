# Hiperaula — Certificación de instalación (Cámara Gesell)

- **Proyecto:** Cámara Gesell — salas de entrada y consola
- **Instalador:** anterior (nombre por confirmar)
- **Revisión / corrección / certificación:** Equipo auditor
- **Fecha de inicio:** 2026-12-16
- **Estado global:** EN REVISIÓN — todos los ítems arrancan NO VERIFICADOS
- **Documento base:** informe de estado del instalador (2026-12-16), referencia interna no incluida en la versión pública

> Versión pública. No incluye credenciales, direcciones IP, seriales ni detalles de la red institucional.

## Regla de trabajo

- Un ítem solo pasa a **OK** con evidencia (foto, video, grabación, medición, captura de pantalla).
- Estados: **NV** = No verificado · **OK** = verificado y cumple · **FALLA** = no cumple (genera NCR) · **N/A** = fuera de alcance · **CERRADO** = corregido y retesteado.
- La configuración "as-found" se registra antes de cambiar nada.
- "No probado" = no certificado.
- No se emite certificado final con NCR crítica o mayor abierta.

## Sistema según informe del instalador (hipótesis inicial, no verificada)

- **Audio de sala:** 4 micrófonos de techo (2 sala entrada, 2 sala consola) → mixer K-Acoustic KC4 PRO (canales 1–4) → MAIN OUT → entrada LINE del Dome Core 240 → parlantes de techo en línea 70 V, zonas CH1–CH4.
- **Audio hacia ATEM / NUC:** salida REC del mixer (fila superior de RCA: blanco L, rojo R) → cable RCA a 3,5 mm → [aislador de tierra 3,5 mm, por comprar] → ATEM Mini Extreme MIC 1 (no HEADPHONE) → NUC por USB.
- **Video:** 3 cámaras + NUC al ATEM (entradas 1–3 cámaras, entrada 4 NUC; asignación deducida del multiview); OUT 1 → monitor; OUT 2 → Kramer TX → UTP → Kramer RX → data Epson/TV de la sala de entrada (por confirmar).
- **Control de cámaras:** AViPAS por placa CONTROL CAM.
- **Otros:** disco USB para grabación; headset inalámbrico del profesor por comprar.

## Pendientes declarados por el instalador (estado inicial)

| ID | Pendiente | Impacto | Estado |
|---|---|---|---|
| P-01 | Pitido al conectar mixer REC → ATEM MIC 1; audio hacia ATEM/NUC pendiente | Bloquea grabación / videollamada | ABIERTO |
| P-02 | Video OUT 2 → Kramer → data de la sala de entrada "por confirmar" | Función sin verificar | ABIERTO |
| P-03 | Asignación de entradas del ATEM deducida del multiview | Mapa sin confirmar | ABIERTO |
| P-04 | Micrófono headset inalámbrico del profesor por comprar | Función faltante | ABIERTO |
| P-05 | Aislador de tierra 3,5 mm por comprar | Solución propuesta al pitido | ABIERTO |
| P-06 | Pauta de pruebas A/B/C, mapa de canales/zonas, marcas de perillas y as-built sin ejecutar | Documentación | ABIERTO |
| P-07 | Modo del Dome Core, taps de parlantes y suma de potencia sin documentar | Verificación pendiente | ABIERTO |

## Matriz de verificación

### 0. Documental, inventario y seguridad

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| G-01 | Inventario y estado físico | Modelos, seriales, fotos frente/atrás del rack; sin humedad, corrosión ni daño; ventilación | NV | |
| G-02 | Energía y tierra | Tensión y tierra verificadas; ATEM, mixer y Dome Core en la misma barra/regulador; sin cadenas | NV | |
| D-01 | Documentación del instalador | Alcance contratado, planos as-built, configuración guardada, garantías, manuales | NV | |
| S-01 | Seguridad operativa | Línea 70 V manipulada con amp apagado; +48 V apagado antes de conectar/desconectar; orden de encendido/apagado | NV | |

### 1. Mapa físico real (no confiar en etiquetas)

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| M-01 | 4 micrófonos de techo → canales 1–4 del KC4 PRO | Prueba de golpecito/voz por micrófono y lectura PFL; mapa real por sala | NV | |
| M-02 | MAIN OUT del mixer → entrada LINE del Dome Core | Seguimiento de cable punta a punta; sin adaptadores dudosos | NV | |
| M-03 | Fila REC vs PLAY y cable RCA → 3,5 mm → ATEM MIC 1 | Confirmar cuál fila RCA es REC y cuál PLAY; cable estéreo TRS; plug en MIC 1, no en HEADPHONE | NV | |
| M-04 | Zonas CH1–CH4 → parlantes de cada sala | Encender/apagar zona por zona y mapear qué parlantes suenan | NV | |
| M-05 | Cámaras 1–3 y NUC → HDMI 1–4 del ATEM | Aislar cada fuente y confirmar entrada en el multiview | NV | |
| M-06 | OUT 1 → monitor; OUT 2 → Kramer TX → RX → data Epson/TV | Seguimiento de cable y prueba de imagen en el data | NV | |
| M-07 | USB al NUC, disco USB, red Kramer punto a punto, etiquetas | Etiquetas coinciden con la realidad; UTP directo sin switch; red institucional: no se modifica | NV | |

### 2. Video y control

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| V-01 | Multiview: 4 fuentes y formato estable | Cámaras 1–3 y NUC visibles; sin negro, parpadeo ni ruido; formato consistente | OK* | Equipo auditor, 16-12: "cámaras todas OK". Falta evidencia adjunta y confirmar NUC/CAM 4. |
| V-02 | OUT 1 al monitor | Imagen estable y limpia en el monitor; sin realimentación de pantalla | NV | Fotos 16-12: el monitor muestra el NUC (entrada 4 del ATEM, que corre ATEM Software Control) dentro del multiview → la pantalla se repite (lazo de video); además "Camera 5" vacío. Pendiente separar pantalla de control de la fuente que va al ATEM y dejar multiview limpio de 4 vistas (CAM 1–3 + NUC). |
| V-03 | Video a la sala de entrada (Kramer → data) | Imagen estable en el data Epson/TV; EDID/resolución OK | NV | |
| V-04 | Control AViPAS | PTZ, foco y presets de cada cámara; mapeo puerto → cámara | OK* | Equipo auditor, 16-12: reportado OK. Falta evidencia y mapeo puerto → cámara. |
| V-05 | NUC reconoce el ATEM | Windows ve "Blackmagic ATEM" como cámara y micrófono | NV | |
| V-06 | Grabación a disco USB | Grabar 2 min, reproducir en otro PC: audio/video sincronizados, sin cortes | NV | |

### 3. Audio de sala

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| A-01 | Identificación de micrófonos y canales 1–4 | Mapa canal → sala/micrófono, con evidencia | NV | |
| A-02 | Tipo de micrófono y +48 V | Verificar si necesitan phantom; KC4 PRO tiene +48 V general; no aplicar a dinámicos/receptor | NV | |
| A-03 | Ganancia, HPF y EQ | GAIN 12 h, fader 0, voz normal → PFL amarillo sin rojo; HPF; perillas marcadas con foto | NV | |
| A-04 | Ruta de sala y nivel | MAIN OUT → LINE del Dome Core; selector en LINE (no BT/FM/USB/SD); volumen sin saturación | NV | |
| A-05 | Modo y carga del Dome Core | Modo 70 V / 100 V / 4–16 Ω coincide con parlantes; taps leídos y sumados: ≤ 240 W (ideal ≤ 192 W) | NV | |
| A-06 | Zonas CH1–CH4 y parlantes | Todos los parlantes de ambas salas suenan; sin rattle, vibración ni cortes | NV | |
| A-07 | Acople, inteligibilidad y ruido base | Límite de acople por sala anotado; hum/hiss/RF con y sin cable al ATEM | NV | |
| A-08 | Prioridad de micrófono del Dome Core | Verificar si está activa y si baja/silencia LINE al hablar por MIC 1/2 | NV | |

### 4. Audio hacia ATEM / NUC y pitido

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| T-01 | Configuración "as-found" del ATEM | Captura de ⚙ → Audio → General (Mic 1/2) y del mezclador de audio (CAM1–CAM4, Mic 1) antes de cambiar nada | NV | |
| T-02 | Configuración correcta del ATEM | Mic 1 = **Line** (no Mic + Plug-in power), Mic 1 ON, CAM1–CAM4 audio OFF (sin ON ni AFV); persiste tras cerrar/reabrir | NV | |
| T-03 | Prueba del pitido sin aislador | Con Mic 1 en Line y el cable conectado: ¿desaparece el pitido? Si persiste, diagnóstico de loop (HDMI/USB/red/barra) y solución | NV | |
| T-04 | Nivel de entrada al ATEM | Voz normal → medidor Mic 1 en amarillo sin rojo; canales L/R presentes | NV | |
| T-05 | Grabación NUC / videollamada | Grabadora de sonido 30 s; grabación 2–5 min con ambas salas; prueba de Meet: sin eco ni pitido | NV | |
| T-06 | Dependencia del master / AUX 1 | Verificar si el nivel del REC cambia al mover el master de sala; evaluar AUX 1 como mejora documentada | NV | |

### 5. Headset del profesor

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| H-01 | Headset inalámbrico del profesor | Existencia/compra; RF, batería y alcance; conexión a PLAY RCA o 1/4" sin +48 V; audible en la otra sala y en la grabación | NV | |

### 6. Prueba integral y cierre

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| C-01 | Burn-in integral | Sesión de 30–60 min con todo activo: mics, ambas salas, grabación, videollamada, video al data, luces/proyector; sin fallas ni sobrecalentamiento | NV | |
| C-02 | Dossier as-built | Mapa de canales/zonas/entradas, taps y suma, modos, niveles, versiones, IPs, fotos, configuración guardada, acta de entrega | NV | |
| C-03 | Dictamen y certificado | NCR críticas y mayores cerradas; certificado con alcance y excepciones | NV | |

## Registro de NCR

| NCR | Ítem | Hallazgo | Severidad | Responsable | Plazo | Estado | Retest |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Bitácora cronológica

| Fecha / hora | Ítem(s) | Acción / hallazgo | Evidencia | Responsable |
|---|---|---|---|---|
| 2026-12-16 | — | Creada la bitácora a partir del informe del instalador. Todos los ítems arrancan NV. | Informe del instalador (referencia interna) | Equipo auditor |
| 2026-12-16 | V-01, V-04 | Equipo auditor reporta cámaras OK; en curso prueba de micrófonos y parlantes. Consulta por estética del monitor (workspace ATEM Software Control con "Camera 5" vacío). | Reporte verbal + foto del monitor | Equipo auditor |
| 2026-12-16 | V-02 | Observado lazo de video en monitor de consola: el NUC (entrada 4 del ATEM) corre ATEM Software Control y su propia pantalla aparece dentro del multiview, realimentándose ("se ve el NUC repetido"). Se propone separar pantalla de control de la fuente NUC y dejar el monitor con el multiview limpio del ATEM. | Fotos del monitor (16-12) | Equipo auditor |

## Próximo paso

- **A-01 (en curso):** identificar cada micrófono de techo y su canal en el KC4 PRO (golpecito/voz con PFL, un canal por vez) y anotar sala → canal.
- **T-01 (pendiente):** registrar el estado "as-found" de la configuración de audio del ATEM (captura de ⚙ → Audio → General y del mezclador), sin modificar nada todavía.
