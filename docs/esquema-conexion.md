# Esquema de conexión propuesto — sala de clases con videollamada a otras sedes

Propuesta de cableado y configuración con el equipamiento existente (2026-12-16). Reemplaza el ruteo armado para el uso anterior. **Supuestos:** el aula es la "sala de entrada" y la "sala consola" es sala técnica/operador; los microphones de techo del aula no se refuerzan en los parlantes del aula (evita acople y eco); las otras sedes ven la cámara del aula y oyen los microphones del aula; el aula ve la videollamada en el data y oye a las otras sedes por los parlantes.

## Idea del diseño

- **Hacia las otras sedes (NUC → Meet):** cámaras → ATEM (programa) + microphones → mixer → REC → ATEM Mic 1 → USB del ATEM → NUC. El NUC es la cámara y el micrófono de la videollamada.
- **Hacia el aula:** audio del NUC → Dome Core (LINE) → parlantes; video del NUC → ATEM IN 4 → ATEM OUT 1 → Kramer → data del aula (el data está en la sala de al lado). El NUC nunca entra al programa, así no hay realimentación.
- **Operador:** pantalla propia del NUC con ATEM Software Control y Meet; el Meet a pantalla completa en la segunda salida del NUC (la que va al ATEM).

## Audio

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 1 | Micrófonos de techo del aula | KC4 PRO canales 1–4 | XLR | Identificar canales (A-01). Los mics de la sala técnica se bajan/mutean si no deben ir a la llamada. +48 V solo si los mics lo requieren. |
| 2 | KC4 PRO salida **REC** (RCA L/R) | ATEM **MIC 1** (3,5 mm) | RCA a 3,5 mm estéreo (el actual) | Es la mezcla de microphones que va a las otras sedes. En el ATEM: Mic 1 = **Line**. |
| 3 | KC4 PRO **MAIN OUT** | Dome Core LINE | — | **Desconectar** (o dejar desenchufado y etiquetado): los mics no deben sonar en el aula. |
| 4 | NUC salida de audio 3,5 mm | Dome Core **LINE IN** (RCA L/R) | 3,5 mm estéreo a doble RCA | Audio de las otras sedes hacia los parlantes del aula. Windows: salida = 3,5 mm/Realtek. Meet: altavoz = ese dispositivo; micrófono y cámara = Blackmagic ATEM. |
| 5 | Dome Core salidas CH1–CH4 | Parlantes de techo | Línea 70 V (sin cambios) | Verificar modo 70 V, taps y suma ≤ 240 W (A-05/A-06). |
| 6 | (Opcional, cuando exista) receptor del headset | KC4 PRO **PLAY** (RCA) | 6,3 mm a RCA | El docente se oye en las otras sedes; no entra al aula. |

## Video

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 7 | Cámaras 1–3 | ATEM IN 1–3 | HDMI (sin cambios) | Verificar que encuadren el aula; la cámara del aula es la de programa. |
| 8 | NUC, segunda salida de video (USB-C → HDMI) | ATEM **IN 4** | Adaptador USB-C a HDMI + HDMI | Meet a pantalla completa en esa salida. No poner IN 4 en programa. |
| 9 | NUC, salida HDMI principal | Monitor Samsung (operador) | HDMI | ATEM Software Control + ventana de Meet. El Samsung es el único monitor y está colgado del NUC. |
| 10 | ATEM OUT 1 | Kramer TX → UTP → Kramer RX → data del aula | HDMI + UTP punto a punto (ya conectado) | El data está en la sala de al lado. En el ATEM: **OUT 1 = Input 4 (NUC)**, no Program. El aula ve la videollamada. |
| 11 | ATEM OUT 2 | Libre (opcional: monitor para Multiview) | HDMI | En el ATEM: OUT 2 = Multiview de 4 vistas (CAM 1, CAM 2, CAM 3, NUC), solo si se agrega un monitor. |
| 12 | ATEM USB | NUC | USB (sin cambios) | Cámara y micrófono de la videollamada: programa (cámaras) + Mic 1 (micrófonos). |

## Configuración del ATEM

- Mic 1 = **Line** (no Mic + Plug-in power); Mic 1 ON; Mic 2 OFF; CAM1–CAM4 (y 5–8) audio OFF, sin AFV.
- Labels: CAM 1 / CAM 2 / CAM 3 / NUC (nombre largo y corto).
- **OUT 1 = Input 4 (NUC)** (va al data del aula); OUT 2 = Multiview de 4 vistas, solo si se agrega un monitor.
- Programa: cámara del aula. Nunca dejar IN 4 en programa durante la videollamada.
- File → Save Startup State.

## Pruebas después de conectar

1. Hablar en el aula: medidor Mic 1 del ATEM en amarillo, sin pitido; el NUC/Meet recibe el micrófono.
2. Audio de prueba desde el NUC: se oye en los parlantes del aula; la otra sede no se oye a sí misma (eco).
3. El data del aula muestra el Meet (participantes remotos); la otra sede ve la cámara del aula.
4. Videollamada real de prueba con otra sede (T-05) y verificación de T-07.

## Requisitos y alternativas

- **Adaptador USB-C a HDMI** (o segunda salida de video) para el NUC: es lo que permite tener pantalla de operador y pantalla de videollamada por separado. Sin eso, alternativa: controlar el ATEM desde un notebook y dejar el NUC con su único HDMI hacia ATEM IN 4.
- **Cable 3,5 mm estéreo a doble RCA** para NUC → Dome Core LINE.
- Si el aula necesita refuerzo local del docente, hay que agregar una ruta (por ejemplo receptor del headset → MIC1 del Dome Core, con prioridad) o mantener MAIN → LINE con los mics del aula muy bajos. No está en esta propuesta.
- El NUC debe corregirse antes (NCR-PC-01/02: energía y software/driver).
