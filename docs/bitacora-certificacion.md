# Hiperaula — Certificación de instalación (sala de clases con videollamada a otras sedes)

- **Proyecto:** Hiperaula — sala de clases con videollamada a otras sedes (salas de entrada y consola)
- **Uso:** **sala de clases normal** y transmisión de la clase **por videollamada a otras sedes** (informado por facultad, 16-12). **Ya no es Cámara Gesell.**
- **Instalador:** anterior (nombre por confirmar)
- **Revisión / corrección / certificación:** Equipo auditor / equipo
- **Fecha de inicio:** 2026-12-16
- **Alcance:** dejar cámaras y audio funcionando para uso de **sala de clases normal** y **videollamada de la clase a otras sedes**: los remotos ven y oyen la clase (cámaras y micrófono al ATEM) y el aula oye a los remotos por los parlantes y ve la videollamada en el monitor del NUC (no hay data). Streaming abierto (ST-01…ST-04) queda N/A salvo que facultad lo pida. No incluye separación de mezclas por sala (A-09): no se ejecuta. Confirmado por Equipo auditor / facultad, 16-12.
- **Estado global:** EN REVISIÓN — todos los ítems arrancan NO VERIFICADOS
- **Documento base:** informe de estado del instalador (2026-12-16), referencia interna no incluida en la versión pública

> Versión pública. No incluye credenciales, direcciones IP, seriales, SSID, rutas locales ni detalles de la red institucional.

## Regla de trabajo

- Un ítem solo pasa a **OK** con evidencia (foto, video, grabación, medición, captura de pantalla).
- Estados: **NV** = No verificado · **OK** = verificado y cumple · **FALLA** = no cumple (genera NCR) · **N/A** = fuera de alcance · **CERRADO** = corregido y retesteado.
- La configuración "as-found" se registra antes de cambiar nada.
- "No probado" = no certificado.
- No se emite certificado final con NCR crítica o mayor abierta.

## Cambio de uso (2026-12-16)

Facultad informó que el recinto será una **sala de clases normal** y además quieren **transmitir la clase por videollamada a otras sedes**. La instalación fue relevada como Cámara Gesell (dos salas + consola); gran parte del equipamiento es reutilizable, pero el diseño/ruteo actual no responde a este uso. Puntos a revisar/corregir:

- **Audio del remoto a parlantes (NCR-VC-01 / T-07):** hoy Windows salida = audífonos y no hay ruta NUC→mixer; el aula no oiría a las sedes remotas. Corrección: NUC 3,5 mm → PLAY del KC4 PRO y ATEM desde AUX 1 (mix-minus).
- **Audio de la sala al ATEM (T-01…T-04):** pitido pendiente; Mic 1 debe estar en Line; CAM1–CAM4 audio OFF.
- **Pantalla (V-02 / NCR-VC-02):** el data fue desconectado y ya no existe; el único display es el monitor Samsung. Con un solo monitor, el aula ve la videollamada en la pantalla del NUC (Meet) y el control del ATEM se hace desde el mismo NUC o desde el panel frontal/AViPAS. NCR-VC-02 pasa a N/A.
- **Cámaras (V-01/ST-02):** verificar que las 3 cámaras encuadren el aula; el informe ubica cámara 1 en sala entrada y cámaras 2 y 3 en sala consola, a revisar con el nuevo uso.
- **Micrófonos (A-01/A-03):** verificar que los 4 micrófonos de techo cubran el aula y que el headset (no instalado) sea necesario o no.
- **NUC (NCR-PC-01/02):** bugchecks y suspensión a los 60 min incompatibles con una clase transmitida.
- **Streaming abierto (ST-01…ST-04):** N/A mientras el requisito sea videollamada a otras sedes.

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
| G-01 | Inventario y estado físico | Modelos, seriales, fotos frente/atrás del rack; sin humedad, corrosión ni daño; ventilación | NV | Inventario preliminar en `docs/inventario-equipos.md`. NUC identificado por auditoría software 16-12: Intel NUC10i3FNK, Windows 11 Enterprise. Faltan modelos/seriales del resto (cámaras, micrófonos, parlantes, monitor, Kramer, data, disco) y fotos del rack. |
| G-02 | Energía y tierra | Tensión y tierra verificadas; ATEM, mixer y Dome Core en la misma barra/regulador; sin cadenas | NV | Del NUC (auditoría 16-12): plan Equilibrado con suspensión a los 60 min en CA y suspensión selectiva USB activa (ver NCR-PC-02). Falta verificar energía/tierra del rack completo. |
| D-01 | Documentación del instalador | Alcance contratado, planos as-built, configuración guardada, garantías, manuales | NV | |
| S-01 | Seguridad operativa | Línea 70 V manipulada con amp apagado; +48 V apagado antes de conectar/desconectar; orden de encendido/apagado | NV | |

### 1. Mapa físico real (no confiar en etiquetas)

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| M-01 | 4 micrófonos de techo → canales 1–4 del KC4 PRO | Prueba de golpecito/voz por micrófono y lectura PFL; mapa real por sala | NV | |
| M-02 | MAIN OUT del mixer → entrada LINE del Dome Core | Seguimiento de cable punta a punta; sin adaptadores dudosos | NV | |
| M-03 | Fila REC vs PLAY y cable RCA → 3,5 mm → ATEM MIC 1 | Confirmar cuál fila RCA es REC y cuál PLAY; cable estéreo TRS; plug en MIC 1, no en HEADPHONE | NV | |
| M-04 | Zonas CH1–CH4 → parlantes de cada sala | Encender/apagar zona por zona y mapear qué parlantes suenan | NV | |
| M-05 | Cámaras 1–3 y NUC → HDMI 1–4 del ATEM | Aislar cada fuente y confirmar entrada en el multiview | NV | Auditoría NUC 16-12: el EDID "BMD HDMI" (NUC→ATEM) no aparece presente en Windows; confirmar físicamente que el HDMI del NUC llega a la entrada 4. |
| M-06 | Salidas HDMI del ATEM y conversores Kramer | Salida del ATEM → TX (rack) → UTP → RX → faceplate → monitor; la otra salida sin uso. Data desconectado. | NV | 16-12: conversores Kramer TP-580T/TP-580R en uso (4 unidades); el del rack está etiquetado “Salida Monitor NUC”. Verificar LINK en cada unidad. |
| M-07 | USB al NUC, disco USB, red Kramer punto a punto, etiquetas | Etiquetas coinciden con la realidad; UTP directo sin switch; red institucional: no se modifica | NV | |

### 2. Video y control

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| V-01 | Multiview: 4 fuentes y formato estable | Cámaras 1–3 y NUC visibles; sin negro, parpadeo ni ruido; formato consistente | OK* | Equipo auditor, 16-12: "cámaras todas OK". Confirmado: son solo 3 cámaras (entradas 1–3); entrada 4 = NUC, no es cámara. Con el nuevo uso (sala de clases + videollamada), verificar que las 3 cámaras encuadren el aula: el informe ubica cám 1 en sala entrada y cám 2/3 en sala consola. Falta evidencia adjunta. |
| V-02 | Monitor único (Samsung) como pantalla del NUC | El monitor muestra solo el NUC (Meet), con imagen estable | NV | 16-12: NUC → ATEM IN 4 y la salida de video del ATEM configurada en Input 4, con el monitor en esa salida. Verificar estabilidad, que Meet se vea y que el programa quede en cámara. Sin data. |
| V-03 | Video a la sala de entrada (Kramer → data) | Ya no aplica: el data fue desconectado | N/A | 16-12: el data se desconectó y ya no forma parte del sistema. |
| V-04 | Control AViPAS | PTZ, foco y presets de cada cámara; mapeo puerto → cámara | OK* | Equipo auditor, 16-12: reportado OK. Falta evidencia y mapeo puerto → cámara. |
| V-05 | NUC reconoce el ATEM | Windows ve "Blackmagic ATEM" como cámara y micrófono | OK | Auditoría read-only NUC 16-12: Windows reconoce el ATEM Mini Extreme como cámara ("Blackmagic Design"), micrófono activo ("Blackmagic Design") y dispositivo de medio. Evidencia: informe de auditoría de software del NUC (2026-12-16). |
| V-06 | Grabación a disco USB | Grabar 2 min, reproducir en otro PC: audio/video sincronizados, sin cortes | NV | Auditoría NUC 16-12: no hay disco USB montado en el NUC (la grabación va al ATEM). Sigue NV. |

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
| A-09 | Audio cruzado entre salas (A↔B) con dos Dome Core 240 | Sala A se escucha en Sala B y Sala B en Sala A; Sala B es la sala de streaming | NV | 17-12: diseño definido por Equipo auditor. KC4 PRO: CH 1–2 (mics Sala A) PAN L, AUX 1 = 0; CH 3–4 (mics Sala B) PAN R, AUX 1 = 12 h. MAIN L → Dome N.º 1 (parlantes Sala B); MAIN R → Dome N.º 2 (parlantes Sala A). AUX 1 → ATEM MIC 1 (solo mics de Sala B, para Meet). Los dos Dome quedan en el rack; solo cambia de lado el conector de parlantes. Falta cablear, mapear mics y verificar que PLAY no pase a AUX 1. |

### 4. Audio hacia ATEM / NUC y pitido

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| T-01 | Configuración "as-found" del ATEM | Captura de ⚙ → Audio → General (Mic 1/2) y del mezclador de audio (CAM1–CAM4, Mic 1) antes de cambiar nada | NV | |
| T-02 | Configuración correcta del ATEM | Mic 1 = **Line** (no Mic + Plug-in power), Mic 1 ON, CAM1–CAM4 audio OFF (sin ON ni AFV); persiste tras cerrar/reabrir | NV | |
| T-03 | Prueba del pitido sin aislador | Con Mic 1 en Line y el cable conectado: ¿desaparece el pitido? Si persiste, diagnóstico de loop (HDMI/USB/red/barra) y solución | NV | |
| T-04 | Nivel de entrada al ATEM | Voz normal → medidor Mic 1 en amarillo sin rojo; canales L/R presentes | NV | |
| T-05 | Grabación NUC / videollamada de la clase a otras sedes | Grabadora de sonido 30 s; grabación 2–5 min; videollamada real (Meet/Zoom/Teams) de la clase a otras sedes con un segundo equipo: las sedes remotas deben ver y oír la clase (cámaras + micrófono vía ATEM) y el aula debe oír a las sedes remotas por los parlantes y ver la videollamada en el monitor del NUC; sin eco, pitido ni cortes. | NV | Requisito confirmado 16-12 (facultad): sala de clases normal + transmitir la clase por videollamada a otras sedes. Sin data: el único display es el monitor del NUC. El audio del remoto debe salir por los parlantes (T-07); los mics deben llegar al ATEM (hoy sin cable). |
| T-06 | Dependencia del master / AUX 1 | Verificar si el nivel del REC cambia al mover el master de sala; evaluar AUX 1 como mejora documentada | NV | |
| T-07 | Retorno de audio remoto a parlantes | Audio del NUC (videollamada) → KC4 PRO PLAY (RCA) desde el extractor de audio HDMI en el rack (entre el TP-580R y el ATEM IN 4), o a la entrada AUX/MIC2 del Dome N.º 1 (solo Sala B); el remoto no se oye a sí mismo. | NV | 17-12: sin conectar. El NUC no tiene salida de audio analógica. Método: extractor HDMI en el rack (o receptor TP-580RA) → 3,5 mm a doble RCA → PLAY; en Windows la salida es el HDMI (ATEM) y el audio de IN 4 sigue OFF. Verificar que PLAY no llegue a AUX 1 (si llega, usar la entrada AUX del Dome 1). Alternativa: adaptador USB de audio + cable largo. Bluetooth descartado. |

### 5. Headset del profesor

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| H-01 | Headset inalámbrico del profesor | Existencia/compra; RF, batería y alcance; conexión a PLAY RCA o 1/4" sin +48 V; audible en la otra sala y en la grabación | NV | Auditoría NUC 16-12: headset del profesor no instalado; solo un auricular Bluetooth personal emparejado. Sigue pendiente. |

### 6. Prueba integral y cierre

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| C-01 | Burn-in integral | Sesión de 30–60 min con todo activo: mics, ambas salas, grabación, videollamada, streaming, video al data, luces/proyector; sin fallas ni sobrecalentamiento | NV | |
| C-02 | Dossier as-built | Mapa de canales/zonas/entradas, taps y suma, modos, niveles, versiones, IPs, fotos, configuración guardada, acta de entrega | NV | |
| C-03 | Dictamen y certificado | NCR críticas y mayores cerradas; certificado con alcance y excepciones | NV | |

### 7. Streaming

| ID | Punto a verificar | Criterio / evidencia | Estado | Notas / evidencia |
|---|---|---|---|---|
| ST-01 | Arquitectura de streaming abierto y conectividad | Definir si streamea el ATEM directo por Ethernet o el NUC por software (OBS/app); confirmar salida a Internet, velocidad/estabilidad y restricciones de la red institucional; plataforma y stream key (no publicar). | N/A | Reemplazado: facultad informó 16-12 que el requisito es **videollamada de la clase a otras sedes** (T-05/T-07), no streaming abierto. Se mantiene como referencia por si se pide. NUC hoy solo Wi-Fi; Ethernet del ATEM sin verificar. |
| ST-02 | Cámaras como fuentes de video | Probar cada una de las 3 cámaras (y NUC/screen share si aplica) en programa y verificar que la salida muestra la fuente seleccionada; sin negro, parpadeo ni desincronización; formato/resolución estables. | N/A | Cubierto por V-01, T-05 y la verificación de encuadre de cámaras para el aula (sala de clases + videollamada). |
| ST-03 | Micrófonos como audio del programa | Todos los micrófonos de sala (canales 1–4) y el headset (cuando exista) deben entrar al programa del ATEM vía Mic 1 (Line) con CAM1–CAM4 audio OFF; medidores en amarillo sin rojo; sin pitido, zumbido ni clipping. | N/A | Cubierto por A-01…A-03, T-02…T-05; si se usa AUX 1 como mix-minus (T-07), confirmar que los 4 micrófonos estén asignados a AUX 1 y que el retorno PLAY no entre. |
| ST-04 | Prueba de emisión real | Transmitir a la plataforma acordada en modo privado/no listado; verificar desde un segundo dispositivo video y audio sincronizados, todas las cámaras y voces, sin cortes. | N/A | Cubierto por T-05 con videollamada real a otras sedes. |

## Hallazgos de la auditoría de software del NUC (2026-12-16)

- **Equipo:** Intel NUC10i3FNK, Windows 11 Enterprise, ATEM Software Control en ejecución. **V-05 OK**: Windows reconoce el ATEM Mini Extreme como cámara ("Blackmagic Design"), micrófono activo ("Blackmagic Design") y dispositivo de medio.
- **Estabilidad del kernel (NCR-PC-01):** 4 bugchecks en 5 días (12, 15×2 y 16 de diciembre): 3 × `0x9F DRIVER_POWER_STATE_FAILURE` (dos con `SleepInProgress=6`, durante transición de suspensión) y 1 × `0xD1 DRIVER_IRQL_NOT_LESS_OR_EQUAL` con "Controlador posiblemente relacionado: Switchers.sys" (driver USB Blackmagic 4.0.2.0; ATEM Switchers 8.10.1.0 de enero 2023; última publicada 11.0.1 de noviembre 2026).
- **Energía (NCR-PC-02):** plan Equilibrado; suspensión a los 60 min en CA; suspensión selectiva USB activa; Modern Standby S0, sin S3. Incompatible con una consola de grabación.
- **Software/drivers (NCR-PC-03):** Java 7, WinRAR 5.60, Zoom 5.13, BIOS 2022, drivers Intel 2020–2022, paquetes de procedencia desconocida (investigar), HP Insights en un NUC Intel, nombre genérico del equipo.
- **Red:** única conexión por Wi-Fi institucional (WPA2-Enterprise, perfil Público); Ethernet desconectado. Observación: evaluar cableado para consola fija; no modificar la red institucional.
- **Video:** un solo monitor activo Samsung 1920×1080; EDID "BMD HDMI" (NUC→ATEM) y "VM-4H2" (Kramer) no presentes; confirmar rutas físicas (M-05, M-06, V-02, V-03).
- **Grabación:** sin disco USB montado en el NUC (la grabación va al ATEM); V-06 sigue NV.
- **Headset del profesor:** no instalado; solo un auricular Bluetooth personal emparejado; H-01 pendiente.
- **USB desconocido fantasma (Code 45, no presente)** bajo el mismo hub del ATEM: solo vigilar.
- **Sigue NV** todo lo que depende de operación o verificación física: T-01…T-05, A-, M-, G-02, S-01, C-01.
- **Informe completo:** documento de auditoría del NUC (2026-12-16), referencia interna pendiente de adjuntar en versión saneada.

### Plan de corrección propuesto (NUC)

1. **NCR-PC-02 (inmediato):** plan de energía en CA "Nunca suspender", hibernación desactivada, suspensión selectiva USB desactivada, apagado de pantalla "Nunca" (o máximo); evitar reinicios automáticos de Windows Update en horario de sesiones. Mitiga además los 0x9F por transición de suspensión.
2. **NCR-PC-01:** antes de tocar nada, exportar configuración del ATEM (XML/capturas de labels, multiview y audio) y verificar BitLocker/clave de recuperación. Actualizar ATEM Switchers/driver USB a la última versión estable (11.0.1, nov-2026) y el firmware si corresponde; luego BIOS/drivers Intel con respaldo. Monitorear Visor de eventos 48–72 h y durante sesión completa; retestear.
3. **NCR-PC-03:** desinstalar/actualizar Java 7, WinRAR 5.60 y Zoom 5.13; retirar HP Insights (equipo Intel); investigar paquetes de procedencia desconocida; renombrar el equipo según norma institucional. Coordinar con TI si el NUC está administrado.
4. **Red:** evaluar Ethernet para la consola fija si hay punto disponible; mantener Wi-Fi como respaldo.
5. **Documentación:** incorporar el informe completo al expediente interno y publicar la versión saneada en `docs/auditoria-software-nuc-2026-12-16.md`.
6. **Retest:** re-ejecutar auditoría read-only y confirmar ausencia de bugchecks nuevos; recién entonces cerrar NCR-PC-01/02/03.

## Observaciones de diseño

- **Audio cruzado entre salas — 2026-12-17, diseño definido:** con dos Dome Core 240 en el rack sí se pueden tener mezclas independientes por sala. Sala B (NUC + rack, 2 cámaras, 2 parlantes) es la sala de streaming; Sala A se escucha en Sala B y Sala B en Sala A. Ruteo: MAIN L → Dome 1 (Sala B), MAIN R → Dome 2 (Sala A), AUX 1 → ATEM MIC 1 (solo mics de Sala B), audio del NUC por extractor HDMI → PLAY. Ver `docs/esquema-conexion.md`.

## Registro de NCR

| NCR | Ítem | Hallazgo | Severidad | Responsable | Plazo | Estado | Retest |
|---|---|---|---|---|---|---|---|
| NCR-PC-01 | G-01 / Operación NUC | Inestabilidad del kernel: 4 bugchecks en 5 días (12, 15×2, 16 dic): 3 × `0x9F DRIVER_POWER_STATE_FAILURE` (dos con `SleepInProgress=6`, durante suspensión) y 1 × `0xD1 DRIVER_IRQL_NOT_LESS_OR_EQUAL` con "Controlador posiblemente relacionado: Switchers.sys" (driver USB Blackmagic 4.0.2.0; ATEM Switchers 8.10.1.0 ene-2023; última publicada 11.0.1 nov-2026). Riesgo de reinicio y pérdida de control/grabación. | Mayor (Crítica si ocurre en sesión activa) | Por asignar | Por definir | ABIERTO | Corregir energía + actualizar software/driver; monitorear 48–72 h y sesión completa. |
| NCR-PC-02 | Operación NUC (energía) | Plan Equilibrado suspende a los 60 min en CA y suspensión selectiva USB activa; Modern Standby S0 sin S3. Incompatible con consola de grabación. | Mayor | Por asignar | Por definir | ABIERTO | Elevado desde "Menor" (propuesta NUC) por impacto operativo y mitigación de 0x9F. Retest: `powercfg` + sesión. |
| NCR-PC-03 | Inventario software NUC | Software/drivers obsoletos y bloatware: Java 7, WinRAR 5.60, Zoom 5.13, BIOS 2022, drivers Intel 2020–2022, paquetes de procedencia desconocida (investigar), HP Insights en NUC Intel, nombre genérico. | Menor | Por asignar | Por definir | ABIERTO | Revisar política TI/seguridad. |
| NCR-VC-01 | T-05 / T-07 | Videollamada sin audio del remoto por parlantes: el informe del instalador deja Windows salida = audífonos y no existe ruta NUC→mixer; falta retorno a sala y mix-minus para evitar eco. | Mayor | Por asignar | Por definir | ABIERTO | Implementar T-07 y probar T-05 con segundo equipo; sin eco. |
| NCR-VC-02 | V-02 / Videollamada en aula | Pantalla del aula y control del ATEM sin separar | — | — | — | N/A | El data fue desconectado (16-12) y ya no existe; el único display es el monitor del NUC. No se requiere pantalla separada. |

## Bitácora cronológica

| Fecha / hora | Ítem(s) | Acción / hallazgo | Evidencia | Responsable |
|---|---|---|---|---|
| 2026-12-16 | — | Creada la bitácora a partir del informe del instalador. Todos los ítems arrancan NV. | `00-informe-instalador-2026-12-16.pdf` | Equipo auditor |
| 2026-12-16 | V-01, V-04 | Equipo auditor reporta cámaras OK; en curso prueba de micrófonos y parlantes. Consulta por estética del monitor (workspace ATEM Software Control con "Camera 5" vacío). | Reporte verbal + foto del monitor | Equipo auditor |
| 2026-12-16 | V-02 | Observado lazo de video en monitor de consola: el NUC (entrada 4 del ATEM) corre ATEM Software Control y su propia pantalla aparece dentro del multiview, realimentándose ("se ve el NUC repetido"). Se propone separar pantalla de control de la fuente NUC y dejar el monitor con el multiview limpio del ATEM. | Fotos del monitor (16-12) | Equipo auditor |
| 2026-12-16 | V-05, V-02, M-05, M-06, V-06, H-01 | Auditoría read-only de software del NUC (sesión OpenCode en NUC). V-05 pasa a OK (ATEM visto como cámara, micrófono y dispositivo de medio). Hallazgos: 4 bugchecks en 5 días (3×0x9F, 1×0xD1 con Switchers.sys); plan Equilibrado suspende a los 60 min; software/drivers obsoletos; solo Wi-Fi; EDID BMD HDMI/VM-4H2 no presentes; sin disco USB en el NUC; headset no instalado. Se abren NCR-PC-01/02/03. Informe completo en el NUC, pendiente de copiar. | Informe NUC 2026-12-16 (resumen en chat) | Sesión OpenCode NUC / Equipo auditor |
| 2026-12-16 | V-01, A-09 | Confirmado: solo 3 cámaras (entradas 1–3); entrada 4 = NUC. Consulta por separación de audio por sala (Cámara Gesell): el Dome Core 240 no permite mezclas independientes por zona (una entrada estéreo sumada a mono; CH1–CH4 solo volumen). Se registra observación de diseño; requiere 2.ª etapa de amplificación o amp de 2 zonas con entradas independientes desde AUX 1/AUX 2 del KC4 PRO. | Consulta de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Alcance, A-09, T-05 | Equipo auditor confirma el alcance: dejar cámaras y audio funcionando, incluyendo videollamadas. A-09 (separación de mezclas por sala) pasa a N/A: no se ejecuta ni se compra equipamiento. Se detalla criterio de videollamada en T-05. | Confirmación de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | T-05, T-07, NCR-VC-01 | Equipo auditor confirma que el audio del remoto en videollamadas debe salir por los parlantes de la sala. La instalación actual no lo permite (Windows salida = audífonos; sin ruta NUC→mixer). Se agrega T-07 y se abre NCR-VC-01 (Mayor). Corrección factible con el equipamiento actual: NUC 3,5 mm → PLAY del KC4 PRO y ATEM Mic 1 desde AUX 1 (mix-minus). | Confirmación de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Alcance, ST-01…ST-04 | Equipo auditor informa requisito nuevo: hacer streaming, con los micrófonos como micrófonos del programa y las cámaras como fuentes de video. Se agrega sección 7 (ST-01…ST-04) y se actualiza alcance y C-01. Pendiente definir plataforma y si streamea el ATEM por Ethernet o el NUC por software. | Confirmación de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Uso, alcance | Equipo auditor informa cambio de uso: el recinto ya no será Cámara Gesell; será una sala para transmitir en streaming lo que se hace adentro hacia la facultad. Se actualiza el encabezado y el alcance; A-09 queda definitivamente N/A. Se mantiene el requisito de streaming (ST-01…ST-04) y, hasta confirmar, el de videollamada (T-05/T-07, NCR-VC-01). | Confirmación de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Uso, alcance, V-01, V-02, NCR-VC-02 | Facultad informa (relatado por Equipo auditor): el recinto será una **sala de clases normal** y quieren **transmitir la clase por videollamada a otras sedes**. Se actualiza uso/alcance; ST-01…ST-04 pasan a N/A salvo confirmación; se refuerza T-05/T-07 y se abre NCR-VC-02 (pantalla del aula vs control). Verificar encuadre de las 3 cámaras hacia el aula. | Informe verbal de facultad (relatado por Equipo auditor, chat) | Equipo auditor |
| 2026-12-16 | Conexión | Se dicta y documenta el nuevo esquema de conexión para el uso de sala de clases + videollamada: mics → mixer → REC → ATEM Mic 1; NUC 3,5 mm → Dome Core LINE (audio remoto al aula); MAIN → Dome Core desconectado; NUC 2.ª salida → ATEM IN 4; ATEM OUT 1 = Input 4 (NUC) hacia el data; OUT 2 = Multiview. Requiere adaptador USB-C a HDMI y cable 3,5 mm a doble RCA. | `docs/esquema-conexion.md` | Equipo auditor |
| 2026-12-16 | Conexión (corrección) | En terreno: el data está en la sala de al lado y está conectado al **ATEM OUT 1** (no al OUT 2); el único monitor (Samsung) está colgado del NUC. Se corrige el esquema: OUT 1 = Input 4 (NUC) para el data; OUT 2 queda libre/Multiview. Avance: 4 mics → KC canales 1–4; KC REC → 3,5 mm estéreo → ATEM MIC 1; MAIN OUT del KC desconectado en ambos extremos; LINE IN del Dome libre. | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Conexión (as-built) | Conectado en terreno: NUC → ATEM IN 4; monitor Samsung → ATEM OUT 2; data (sala de al lado) → ATEM OUT 1 vía Kramer; 4 mics → KC canales 1–4; KC REC → ATEM MIC 1; MAIN OUT del KC desconectado; LINE IN del Dome libre. Limitación: con un solo monitor, el operador ve el NUC solo si OUT 2 = Input 4 y el aula ve el mismo escritorio en el data (OUT 1 = Input 4); falta la 2.ª salida del NUC para separar pantallas y falta el cable NUC → LINE IN del Dome (parlantes sin audio). En foto del KC se ve PFL del canal 1 encendido. | Fotos del KC4 PRO y del frente del ATEM (16-12) + reporte de Equipo auditor | Equipo auditor |
| 2026-12-16 | Uso, V-02, V-03, M-06, NCR-VC-02 | Equipo auditor informa que el data fue desconectado y ya no existe. El único display es el monitor Samsung. Se simplifica el esquema: monitor en el NUC; ATEM OUT 1/OUT 2 sin uso; Kramer sin uso; no se requiere 2.ª salida del NUC. NCR-VC-02, V-03 y M-06 pasan a N/A. | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Conexión (as-built 2) | Estado en terreno: monitor Samsung en faceplate SALIDA (cable "salida monitor NUC"); NUC conectado al ATEM solo por USB; 4 mics → KC canales 1–4; cable RCA→3,5 mm del KC usado para NUC → LINE IN del Dome; KC REC sin cable al ATEM (mics pendientes); MAIN OUT del KC desconectado. El monitor muestra una sola cámara: falta confirmar si está en una salida del ATEM o en el NUC. | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Conexión (as-built 3) | NUC → ATEM IN 4 y salida de video del ATEM configurada en Input 4, con el monitor en esa salida: el monitor muestra solo el NUC. El programa debe quedar en cámara. Los mics siguen sin cable al ATEM (falta un segundo cable RCA→3,5 mm). | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Topología | Equipo auditor aclara: es una sola sala; en un extremo NUC y monitor con 2 faceplates, en el otro el rack, unidos por conversores HDMI↔red (UTP). El audio del NUC al LINE IN del Dome va por cable analógico dentro de la misma sala. Se descartó la conexión Dome ← salida de audífonos del ATEM (es la mezcla de programa; habilitar IN 4 generaría eco). | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-16 | Topología (detalle) | Equipo auditor aclara la limitación: rack en una punta, NUC y monitor en la otra, unidos por faceplates y conversores HDMI↔UTP Kramer TP-580T/TP-580R (4 unidades: 2 TX + 2 RX). Path NUC → faceplate → TX → UTP → RX (rack) → ATEM IN 4; path ATEM OUT → TX (rack, etiquetado “Salida Monitor NUC”) → UTP → RX → faceplate → monitor. Los faceplates 1 y 2 comparten caja y son intercambiables. Los conversores están en uso: se corrige el inventario (no estaban “sin uso”). | Foto del conversor + reporte de Equipo auditor | Equipo auditor |
| 2026-12-17 | Corrección (as-built) | Equipo auditor aclara que nunca dijo que hubiera un cable de audio del NUC al amplificador: la ruta NUC → LINE IN del Dome **no existe**. Se corrige el as-built y T-07. Los conversores Kramer TP-580T/TP-580R no tienen entrada/salida de audio analógico (sus jack de 3,5 mm son IR), así que no sirven para llevar el audio del NUC. Opciones: cable largo 3,5 mm a doble RCA; extractor de audio HDMI en el rack (o RX TP-580RA) → LINE IN del Dome; Bluetooth del NUC al Dome Core. | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-17 | A-09, T-07, inventario | Equipo auditor informa que llegó un segundo Dome Core 240 para separar el audio de los parlantes en las 2 salas, y que el NUC no tiene salida de audio analógica. Se reabre A-09 (pasa de N/A a NV) y se actualiza T-07. Falta definir qué escucha cada sala y cómo se extrae el audio del NUC (HDMI embebido con extractor, adaptador USB o Bluetooth). | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-17 | Documentación | Aparecieron en `docs/` dos PDFs que no generó este agente: `manual-variante-1-completa.pdf` (A↔B + Meet/Zoom, con amplificador 70 V nuevo para Sala A, cajas de mute, USB-C→HDMI y aislador) y `manual-variante-2-solo-sala-b.pdf` (solo Sala B). Ambos asumen jack 3,5 mm en el NUC y el data en Sala A, lo que ya no coincide con lo relevado (NUC sin salida analógica, data desconectado, segundo Dome Core 240 disponible). Deben revisarse antes de usarlos como referencia. | PDFs en `docs/` | Equipo auditor |
| 2026-12-17 | T-07, A-09 | Equipo auditor indica que los dos Dome Core 240 quedan en el rack y solo cambia de lado el conector de los parlantes. Se define el método para sacar el audio del NUC (sin salida analógica): extractor de audio HDMI en el rack entre el TP-580R y el ATEM IN 4 (o receptor TP-580RA), con Windows saliendo por HDMI y el audio de IN 4 en OFF; alternativa con adaptador USB de audio y cable largo; Bluetooth descartado. | Reporte de Equipo auditor (chat) | Equipo auditor |
| 2026-12-17 | A-09, T-07, esquema | Equipo auditor define el plan: Sala B (NUC + rack, 2 cámaras, 2 parlantes) es la sala de streaming; Sala A se escucha en Sala B y Sala B en Sala A. Se reescribe `docs/esquema-conexion.md` con el audio cruzado (MAIN L → Dome 1/Sala B, MAIN R → Dome 2/Sala A, AUX 1 → ATEM MIC 1 con mics de Sala B, audio del NUC por extractor → PLAY). Los dos Dome quedan en el rack. | Reporte de Equipo auditor (chat) | Equipo auditor |

## Próximo paso

- **NUC (corrección):** primero NCR-PC-02 (energía "Nunca suspender" + suspensión selectiva USB off); luego respaldar config ATEM y actualizar ATEM Switchers/driver (NCR-PC-01); retest y monitoreo de eventos 48–72 h.
- **ATEM:** ejecutar la configuración solicitada a la sesión del NUC (labels, Multiview 4 vistas, Mic 1 = Line, CAM1–CAM4 audio OFF, salidas HDMI, Save Startup State).
- **Pantalla:** con un solo monitor hay que elegir: en el NUC (Meet, recomendado para la videollamada) o en una salida del ATEM (multiview de operador). No se pueden tener las dos sin una segunda pantalla.
- **Terreno:** A-01 (identificar micrófonos y canales 1–4), A-06 (mapear zonas CH1–CH4 → parlantes de cada sala) y T-01 (as-found de audio del ATEM).
- **Videollamada (T-07):** falta conectar el audio del NUC al LINE IN del Dome (opciones en `docs/esquema-conexion.md`); después verificar eco y ejecutar T-05 con un segundo equipo.
- **Salas (A-09):** cablear MAIN L → Dome N.º 1 (Sala B), MAIN R → Dome N.º 2 (Sala A) y AUX 1 → ATEM MIC 1; mapear mics CH 1–2 (Sala A) y CH 3–4 (Sala B); verificar que PLAY no pase a AUX 1.
- **Documentación:** incorporar el informe completo del NUC al expediente interno.
- **Conexión:** esquema simplificado: mics → KC → REC → ATEM Mic 1 (pendiente el cable RCA a 3,5 mm); audio del NUC → LINE IN del Dome (pendiente, ver opciones); monitor → NUC vía faceplate y conversores; NUC ↔ ATEM por USB; la otra salida HDMI del ATEM sin uso.
