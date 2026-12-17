# Esquema de conexión — dos salas con audio cruzado y streaming desde Sala B

Estado al 2026-12-17.

- **Sala B** (NUC + rack, 2 cámaras, 2 parlantes) es la sala de streaming: sus cámaras y sus micrófono van al NUC para usarse en Meet.
- **Sala A** se escucha en Sala B y **Sala B** se escucha en Sala A (audio cruzado).
- Los dos **Dome Core 240** quedan en el rack; solo cambia de lado el conector de parlantes.
- El data fue desconectado. El monitor Samsung es la pantalla del NUC (a través del ATEM).

## Topología física

El rack está en una punta de Sala B y el NUC con el monitor en la otra, unidos por faceplates y conversores Kramer HDMI ↔ UTP (TP-580T transmisor / TP-580R receptor, 4 unidades):

- **Path NUC → ATEM:** NUC HDMI → faceplate → TX → UTP → RX (rack) → HDMI → ATEM IN 4.
- **Path ATEM → monitor:** salida de video del ATEM → TX (rack, etiquetado “Salida Monitor NUC”) → UTP → RX → faceplate → monitor Samsung.

Los faceplates 1 y 2 comparten caja y los conversores son del mismo modelo: son intercambiables, lo único que importa es no cruzar los paths. Los LED IN / OUT / LINK / ON de cada conversor sirven para verificar (IN = llega HDMI, LINK = enlace UTP OK).

## Audio

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 1 | Micrófonos de techo de Sala A | KC4 PRO canales 1–2 | XLR | Verificar mapeo (A-01). PAN = L. AUX 1 = 0. |
| 2 | Micrófonos de techo de Sala B | KC4 PRO canales 3–4 | XLR | PAN = R. AUX 1 = 12 h. |
| 3 | KC4 PRO **MAIN L** | Dome Core 240 N.º 1, LINE IN | 6,3 mm/XLR a RCA | Parlantes de Sala B: reproducen los mics de Sala A. |
| 4 | KC4 PRO **MAIN R** | Dome Core 240 N.º 2, LINE IN | 6,3 mm/XLR a RCA | Parlantes de Sala A: reproducen los mics de Sala B. |
| 5 | KC4 PRO **AUX 1** | ATEM **MIC 1** (3,5 mm) | 6,3 mm TS a 3,5 mm TRS | Solo mics de Sala B → Meet. En el ATEM: Mic 1 = Line. Aislador de 3,5 mm solo si reaparece el pitido. |
| 6 | Audio del NUC (videollamada) | KC4 PRO **PLAY** (RCA) | Extractor de audio HDMI en el rack (entre el TP-580R y el ATEM IN 4) → 3,5 mm estéreo a doble RCA | El NUC no tiene salida analógica. Verificar que PLAY no llegue a AUX 1. Alternativa: entrada AUX/MIC2 del Dome N.º 1 (solo Sala B). |
| 7 | KC4 PRO REC | — | — | No se usa: el audio a Meet sale por AUX 1. |
| 8 | Dome N.º 1, zonas | Parlantes de Sala B (2) | Línea 70 V | Verificar modo 70 V y taps. |
| 9 | Dome N.º 2, zonas | Parlantes de Sala A (2) | Línea 70 V | Verificar modo 70 V y taps. |

## Video

| # | Origen | Destino | Cable / conector | Nota |
|---|---|---|---|---|
| 10 | Cámaras de Sala B (2) | ATEM IN 2 e IN 3 | HDMI | Son las de streaming; una de ellas va a programa. |
| 11 | Cámara de Sala A | ATEM IN 1 | HDMI | No va a programa salvo que se quiera mostrar Sala A. |
| 12 | NUC HDMI | ATEM **IN 4** | HDMI vía faceplate → TX → UTP → RX (rack) | No poner IN 4 en programa. |
| 13 | Salida de video del ATEM | Monitor Samsung | HDMI vía TX (rack) → UTP → RX → faceplate | En el ATEM: esa salida = **Input 4 (NUC)**. |
| 14 | ATEM USB | NUC | USB | Cámara y micrófono de Meet: programa (cámaras de Sala B) + Mic 1 (mics de Sala B). |

## Configuración

**KC4 PRO**
- CH 1–2 (Sala A): GAIN 12 h, fader 0, PAN = L, AUX 1 = 0.
- CH 3–4 (Sala B): GAIN 12 h, fader 0, PAN = R, AUX 1 = 12 h.
- MAIN L → Dome N.º 1 (Sala B). MAIN R → Dome N.º 2 (Sala A).
- AUX 1 → ATEM MIC 1. PLAY → audio del NUC (verificar que no pase a AUX 1).
- PFL apagado.

**ATEM**
- Mic 1 = **Line**, ON; Mic 2 OFF; CAM1–CAM4 audio OFF, sin AFV.
- Salida del monitor = Input 4 (NUC). Programa = cámara de Sala B.
- File → Save Startup State.

**NUC / Meet**
- Cámara y micrófono = Blackmagic ATEM.
- Altavoz = el HDMI que va al ATEM (el audio sale por el extractor hacia el PLAY); o el adaptador USB de audio si se usa esa alternativa.
- Pantalla en 1920×1080.

## Pruebas

1. Hablar en Sala A: se escucha en los parlantes de Sala B y no en los de Sala A.
2. Hablar en Sala B: se escucha en Sala A y en Meet (la otra sede), no en los parlantes de Sala B.
3. Audio de prueba del NUC: se escucha donde se haya conectado (PLAY = ambas salas; AUX del Dome 1 = solo Sala B) y no vuelve a Meet.
4. Meet de prueba con otra sede: ve las cámaras de Sala B y oye Sala B; sin eco ni pitido.
5. Verificar que PLAY no llegue a AUX 1 y que el audio de IN 4 siga OFF en el ATEM.

## Pendientes

- Extractor de audio HDMI (o receptor Kramer TP-580RA) y cable 3,5 mm estéreo a doble RCA para el punto 6; o adaptador USB de audio + cable largo.
- Dos cables 6,3 mm/XLR a RCA para MAIN L y MAIN R.
- Cable 6,3 mm TS a 3,5 mm TRS para AUX 1 → ATEM MIC 1.
- Aislador de 3,5 mm solo si el pitido reaparece con Mic 1 en Line.
- Verificar modo 70 V y taps de cada Dome y qué parlantes quedan en cada uno.
- Correcciones del NUC (NCR-PC-01/02).
