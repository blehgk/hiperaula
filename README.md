# Hiperaula

Certificación de la instalación de un sistema audiovisual para una **sala de clases con videollamada a otras sedes** (Hiperaula, salas de entrada y consola): revisión, corrección y certificación. Uso: sala de clases normal y transmisión de la clase por videollamada a otras sedes (informado por facultad el 2026-12-16; ya no es Cámara Gesell). Alcance: dejar cámaras y audio funcionando: las sedes remotas ven y oyen la clase y el aula oye a las sedes remotas por los parlantes y ve la videollamada en el monitor del NUC (no hay data).

## Estado actual

| Área | Estado |
|---|---|
| Video: 3 cámaras (entradas 1–3) y control PTZ (AViPAS) | OK reportado (evidencia pendiente); verificar encuadre de las 3 cámaras hacia el aula |
| Windows / NUC reconoce el ATEM (V-05) | OK (auditoría de software 2026-12-16) |
| Monitor único (Samsung) como pantalla del NUC | En verificación: debe mostrar solo el NUC (Meet) |
| NUC: estabilidad, energía y software | **No certificable:** 4 bugchecks en 5 días y suspensión a los 60 min; NCR-PC-01/02/03 abiertos |
| Audio de sala (micrófonos, mixer, 2 × Dome Core 240, parlantes) | En verificación: audio cruzado A↔B y mics de Sala B a Meet |
| Audio hacia ATEM (micrófonos para la videollamada) | Pendiente: falta reconectar KC REC → ATEM Mic 1 (segundo cable) y dejar Mic 1 en Line |
| Videollamada — audio del remoto (T-07 / NCR-VC-01) | Pendiente: el NUC no tiene salida analógica; extractor HDMI en el rack → PLAY del KC4 PRO (o entrada AUX del Dome 1) |
| Audio cruzado entre salas (A↔B) con dos Dome Core 240 (A-09) | Diseño definido 2026-12-17: MAIN L → Dome 1 (Sala B), MAIN R → Dome 2 (Sala A), AUX 1 → ATEM MIC 1 (mics de Sala B); falta cablear y probar |
| Streaming abierto (ST-01…ST-04) | N/A: el requisito es videollamada de la clase a otras sedes |
| Data / Kramer | N/A: el data fue desconectado (2026-12-16); Kramer y salidas HDMI del ATEM sin uso |
| Headset del profesor | Pendiente de compra / instalación (confirmar si aplica) |
| Documentación as-built | Pendiente |

## Documentación

- [Bitácora de certificación](docs/bitacora-certificacion.md)
- [Auditoría de software del NUC — 2026-12-16](docs/auditoria-software-nuc-2026-12-16.md)
- [Inventario preliminar de equipos](docs/inventario-equipos.md)
- [Esquema de conexión](docs/esquema-conexion.md)
- Manuales de variantes en `docs/` (`manual-variante-1-completa.pdf`, `manual-variante-2-solo-sala-b.pdf`): **a revisar**, asumen jack 3,5 mm en el NUC y el data en Sala A

## Cómo leer la bitácora

- Estados: **NV** (no verificado), **OK** (verificado con evidencia), **FALLA** (genera NCR), **N/A**, **CERRADO** (corregido y retesteado).
- Regla: nada se considera OK hasta tener evidencia (foto, grabación, medición o captura). "No probado" = no certificado.
- Severidad de NCR: Crítica, Mayor, Menor, Observación. No se emite certificado final con NCR crítica o mayor abierta.

## Alcance

Este repositorio contiene la documentación de auditoría y certificación. No incluye credenciales, direcciones IP, seriales, SSID, configuraciones sensibles ni el informe original del instalador. Las evidencias se agregan solo cuando están saneadas y autorizadas.

## Estructura

- `docs/bitacora-certificacion.md` — matriz de verificación, registro de NCR, bitácora cronológica y próximo paso.
- `docs/auditoria-software-nuc-2026-12-16.md` — resumen público de la auditoría read-only del NUC.
- `docs/inventario-equipos.md` — inventario preliminar de equipos.
- `docs/esquema-conexion.md` — esquema de conexión para el uso actual.
