# Inventario de equipos — 2026-12-16

Inventario preliminar armado con el informe del instalador, la auditoría de software del NUC (2026-12-16) y las fotos relevadas. Los campos marcados "por confirmar" se completan en la verificación física (G-01).

## Video y control

| Equipo | Marca / modelo | Ubicación | Rol / conexión | Pendiente |
|---|---|---|---|---|
| Cámaras (3) | Por confirmar | Cámara 1: sala entrada · Cámaras 2 y 3: sala consola | Video a ATEM HDMI IN 1–3; control PTZ por placa CONTROL CAM | Marca, modelo, serial, firmware, formato de salida |
| Control de cámaras | AViPAS (modelo por confirmar) | Escritorio consola | Teclado/joystick PTZ; controla las 3 cámaras vía placa CONTROL CAM | Modelo, mapeo puerto → cámara |
| Switcher / mezclador de video | Blackmagic ATEM Mini Extreme | Rack | Entradas 1–3 = cámaras, 4 = NUC; OUT 1 = monitor; OUT 2 = Kramer → data; USB al NUC (cámara/micrófono); USB para grabación; Mic 1 = audio del mixer | Versión de firmware; fuente de cada salida HDMI; configuración de audio guardada |
| PC de consola (NUC) | Intel NUC10i3FNK · Windows 11 Enterprise | Escritorio consola | Corre ATEM Software Control y videollamadas; cámara y micrófono = Blackmagic ATEM. **Sin salida de audio analógica** (variante sin códec): el audio sale por HDMI, USB o Bluetooth | Nombre de equipo genérico; versión de ATEM Software Control/Switchers 8.10.1.0; ver NCR-PC-01/02/03 |
| Monitor de consola | Samsung 1920×1080 | Consola | Único display del sistema; queda como pantalla del NUC (vía faceplate SALIDA, cable "salida monitor NUC") | Modelo; verificar que muestre solo el NUC (V-02) |
| Conversores HDMI ↔ UTP | Kramer TP-580T (TX) / TP-580R (RX), 4 unidades (2 TX + 2 RX) | Rack y extremo NUC/monitor | Path NUC → ATEM IN 4 y path ATEM OUT → monitor | Verificar LINK en cada unidad; el del rack está etiquetado “Salida Monitor NUC” |
| Data / TV sala de al lado | Epson (modelo por confirmar) / TV | Sala de al lado | Desconectado el 2026-12-16; ya no forma parte del sistema | — |
| Placas de conexión | Placas ENTRADA, SALIDA, CONTROL CAM, USB ATEM | Rack / salas | Pasivas de conexión (HDMI, control, USB) | Verificar etiquetado y continuidad |
| Disco USB de grabación | Por confirmar | ATEM (USB) | Grabación de programa en el ATEM | Modelo, capacidad y estado; no aparece montado en el NUC (V-06) |

## Audio

| Equipo | Marca / modelo | Ubicación | Rol / conexión | Pendiente |
|---|---|---|---|---|
| Micrófonos de techo (4) | Por confirmar | 2 sala entrada · 2 sala consola | Canales 1–4 del mixer (mapeo por confirmar) | Marca, modelo, tipo (condensador/dinámico), necesidad de +48 V |
| Mixer | K-Acoustic KC4 PRO | Rack | 4 canales mono (combo XLR/line/insert), 2 AUX + AUX/FX, 2 grupos, MAIN L/R, PLAY/REC RCA, +48 V general, efectos Alesis Microverb4, MP3/Bluetooth/interfaz USB | Mapeo canal → micrófono; prueba de ruteo de AUX 1/PLAY |
| Amplificador | Tecshow Dome Core 240 | Rack | 240 W totales; 4 zonas (CH1–CH4) con volumen independiente sobre el mismo programa mono; modos 70 V / 100 V / 4–16 Ω; line in/out RCA estéreo; 2 entradas mic (MIC1 prioridad), aux, MP3/SD/FM/Bluetooth; recibe MAIN OUT del mixer | Modo de salida, taps y suma de potencia; mapeo de zonas → parlantes |
| 2.º amplificador | Tecshow Dome Core 240 | Por definir (rack o sala) | Para separar el audio de los parlantes entre las 2 salas | Ubicación, modo 70 V/100 V, zonas y qué parlantes alimenta; fuente de audio de cada Dome |
| Parlantes de techo | Por confirmar | Salas de entrada y consola | Línea 70 V; zonas CH1–CH4 | Cantidad, modelo, taps (W), polaridad y distribución por sala |
| Headset del profesor | Por comprar (UHF, receptor XLR o 6,3 mm + pilas) | — | Voz del profesor hacia la otra sala; conexión prevista a PLAY o entrada 1/4" | Definir compra, salida (mic/line) y ruteo (H-01) |
| Aislador de tierra 3,5 mm | Por comprar | — | Solución propuesta al pitido mixer → ATEM | Probar primero ATEM Mic 1 = Line sin aislador (T-02/T-03) |
| Cable XLR de repuesto (3–5 m) | Por comprar | — | Repuesto / conexión del receptor | — |
| Adaptador o cable 6,3 mm a RCA | Por comprar | — | Conexión del receptor del headset a PLAY | — |

## Otros / infraestructura

- **Rack:** nuevo (reemplazó al dañado por humedad); modelo por confirmar.
- **Red:** NUC conectado solo por Wi-Fi institucional (WPA2-Enterprise, perfil Público); Ethernet desconectado. Kramer por UTP punto a punto (sin switch). No modificar la red institucional.
- **Alimentación:** sin documentar (UPS, regulador, barras); pendiente G-02.
- **Periféricos de consola:** teclado Logitech; control AViPAS; otros por confirmar (caja/hub vista en foto).
- **Software del NUC:** ATEM Software Control/Switchers 8.10.1.0 (driver USB Blackmagic 4.0.2.0); Java 7, WinRAR 5.60, Zoom 5.13, HP Insights y paquetes de procedencia desconocida (ver NCR-PC-03).

## Cables y adaptadores necesarios para videollamada (T-07)

- Cable 3,5 mm estéreo a doble RCA (NUC → PLAY del KC4 PRO).
- Adaptador desde AUX 1 (1/4" TRS) para alimentar ATEM Mic 1, o cable equivalente.
- Verificar si hay existencias en el rack antes de comprar.
