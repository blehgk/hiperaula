# Esquema de conexión — sala de clases con videollamada a otras sedes

Estado al 2026-12-16. El data (proyector) fue desconectado y ya no forma parte del sistema. El único display es el monitor Samsung, que queda como pantalla del NUC.

**Actualización 2026-12-17:** llegó un segundo Dome Core 240 para separar el audio de los parlantes entre las 2 salas. El NUC no tiene salida de audio analógica (el audio sale por HDMI embebido, USB o Bluetooth). El ruteo de audio de este documento queda pendiente de redefinir cuando se confirme qué debe escuchar cada sala.

## Topología física (2026-12-16)

Una sola sala: el rack (ATEM, KC4 PRO, Dome Core) está en una punta y el NUC con el monitor en la otra. Los une UTP con conversores Kramer HDMI ↔ red (TP-580T transmisor / TP-580R receptor; 4 unidades en total, 2 TX + 2 RX):

- **Path NUC → ATEM:** NUC HDMI → faceplate → TX → UTP → RX (rack) → HDMI → ATEM IN 4.
- **Path ATEM → monitor:** ATEM salida de video → TX (rack, etiquetado “Salida Monitor NUC”) → UTP → RX → faceplate → monitor Samsung.

Los dos faceplates comparten caja y los conversores son del mismo modelo, así que faceplate 1 y 2 son intercambiables: lo único que importa es que cada path quede consistente de punta a punta. Los LED IN / OUT / LINK / ON de cada conversor sirven para verificar: IN = hay HDMI de entrada, LINK = el enlace UTP está bien.

El audio del NUC hacia el Dome Core **no está conectado**: los conversores TP-580T/TP-580R no tienen entrada ni salida de audio analógico (sus jack de 3,5 mm son de IR). Opciones: cable 3,5 mm estéreo a doble RCA de 10–15 m por la sala; extractor de audio HDMI en el rack entre el RX y el ATEM IN 4 (o receptor TP-580RA, que sí tiene AUDIO OUT analógico) → LINE IN del Dome; o Bluetooth del NUC al Dome Core (más latencia).

## Idea del diseño

- **Hacia las otras sedes (NUC → Meet):** cámaras → ATEM (programa) → USB del ATEM → NUC como cámara; micrófono → KC4 PRO → REC → ATEM Mic 1 → USB del ATEM → NUC como micrófono.
- **Hacia el aula:** audio del NUC → Dome Core (LINE) → parlantes. La videollamada se ve en el monitor del NUC.
- El monitor muestra **solo el NUC** (Meet), a través de una salida del ATEM configurada en **Input 4**. Las cámaras no se muestran en el monitor: las ven las otras sedes en la videollamada.

## Audio

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 1 | Micrófonos de techo del aula | KC4 PRO canales 1–4 | XLR | Identificar canales (A-01). Los mics de la sala técnica se bajan/mutean si no deben ir a la llamada. +48 V solo si los mics lo requieren. |
| 2 | KC4 PRO salida **REC** (RCA L/R) | ATEM **MIC 1** (3,5 mm) | RCA a 3,5 mm estéreo | **Pendiente:** falta este cable. En el ATEM: Mic 1 = Line. |
| 3 | KC4 PRO **MAIN OUT** | Dome Core LINE | — | Desconectado: los mics no suenan en el aula. |
| 4 | NUC salida de audio 3,5 mm | Dome Core **LINE IN** (RCA L/R) | 3,5 mm estéreo a doble RCA | **Pendiente:** no hay cable tendido. Ver opciones al pie. Windows: salida = 3,5 mm/Realtek. Meet: altavoz = ese dispositivo. |
| 5 | Dome Core salidas CH1–CH4 | Parlantes de techo | Línea 70 V (sin cambios) | Verificar modo 70 V, taps y suma ≤ 240 W (A-05/A-06). |
| 6 | (Opcional, cuando exista) receptor del headset | KC4 PRO **PLAY** (RCA) | 6,3 mm a RCA | El docente se oye en las otras sedes; no entra al aula. |

## Video

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 7 | Cámaras 1–3 | ATEM IN 1–3 | HDMI | Verificar que encuadren el aula; la cámara del aula es la de programa. |
| 8 | NUC salida HDMI | ATEM **IN 4** | HDMI vía faceplate → TX → UTP → RX (rack) | El NUC entra al ATEM como fuente. No poner IN 4 en programa. |
| 9 | Salida de video del ATEM (OUT 2 u OUT 1) | Monitor Samsung | HDMI vía TX (rack) → UTP → RX → faceplate | En el ATEM: esa salida = **Input 4 (NUC)**. El monitor muestra solo el NUC (Meet + ATEM Software Control). |
| 10 | ATEM USB | NUC | USB | Cámara y micrófono de la videollamada (programa = cámaras). |
| 11 | La otra salida HDMI del ATEM | Sin uso | — | No hay data ni monitor adicional. |
| 12 | Conversores Kramer TP-580T / TP-580R (4 unidades) | En uso en los dos paths de video | — | El del rack está etiquetado “Salida Monitor NUC”. Verificar LINK en cada unidad. |

## Configuración del ATEM

- Mic 1 = **Line** (no Mic + Plug-in power); Mic 1 ON; Mic 2 OFF; CAM1–CAM4 audio OFF, sin AFV.
- Labels: CAM 1 / CAM 2 / CAM 3 / NUC.
- Programa: cámara del aula. Nunca dejar IN 4 en programa durante la videollamada.
- Salida del ATEM que va al monitor = **Input 4 (NUC)**.
- File → Save Startup State.

## Pruebas después de conectar

1. El monitor muestra el escritorio del NUC y Meet.
2. Hablar en el aula: Mic 1 del ATEM en amarillo, sin pitido; el NUC recibe el micrófono.
3. Audio de prueba desde el NUC: se oye en los parlantes del aula; la otra sede no se oye a sí misma.
4. Videollamada real de prueba con otra sede (T-05): las otras sedes ven la cámara del aula y oyen la clase; el aula ve la videollamada en el monitor y oye a las otras sedes.

## Requisitos pendientes

- **Audio del NUC → Dome (el NUC no tiene salida analógica):** método recomendado, extractor de audio HDMI en el rack entre la salida HDMI del TP-580R y el ATEM IN 4 (o receptor Kramer TP-580RA con AUDIO OUT) → LINE IN del Dome de la sala de clase; en Windows la salida de audio es el HDMI (ATEM) y el audio de IN 4 sigue OFF en el ATEM. Alternativa: adaptador USB de audio en el NUC + cable 3,5 mm estéreo a doble RCA de 10–15 m. Bluetooth al Dome Core descartado por latencia y eco. Los TP-580T/TP-580R no sirven para audio analógico.
- **Cable RCA a 3,5 mm** para KC REC → ATEM MIC 1 (hoy pendiente).
- Correcciones del NUC (NCR-PC-01/02).
- **Segundo Dome Core 240 (17-12):** para separar el audio de los parlantes entre las 2 salas. Falta definir qué escucha cada sala, qué parlantes quedan en cada Dome y de dónde sale el audio del NUC (HDMI embebido con extractor, adaptador USB o Bluetooth).
