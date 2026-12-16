# Hiperaula

Certificación de la instalación de un sistema audiovisual para una **sala de clases con videollamada a otras sedes** (Hiperaula, salas de entrada y consola): revisión, corrección y certificación. Uso: sala de clases normal y transmisión de la clase por videollamada a otras sedes (informado por facultad el 2026-12-16; ya no es Cámara Gesell). Alcance: dejar cámaras y audio funcionando: las sedes remotas ven y oyen la clase y el aula oye a las sedes remotas por los parlantes de la sala.

## Estado actual

| Área | Estado |
|---|---|
| Video: 3 cámaras (entradas 1–3), NUC (entrada 4) y control PTZ (AViPAS) | OK reportado (evidencia pendiente); verificar encuadre de las 3 cámaras hacia el aula para el nuevo uso |
| Windows / NUC reconoce el ATEM (V-05) | OK (auditoría de software 2026-12-16) |
| Multiview / monitor de consola | Observación: lazo de video del NUC (entrada 4) y vista vacía en el multiview |
| NUC: estabilidad, energía y software | **No certificable:** 4 bugchecks en 5 días y suspensión a los 60 min; NCR-PC-01/02/03 abiertos |
| Audio de sala (micrófonos, mixer, Dome Core 240, parlantes) | En verificación |
| Separación de audio por sala (uso anterior Cámara Gesell) | Fuera de alcance: el recinto ya no es Cámara Gesell; no se ejecuta. Observación: el Dome Core 240 no permite mezclas independientes por zona |
| Audio hacia ATEM / NUC (grabación y videollamada) | Pendiente: pitido al conectar la salida REC al ATEM |
| Videollamada — audio del remoto por parlantes de sala | **No cumple aún:** sin ruta NUC→mixer; requiere NUC 3,5 mm → PLAY del KC4 PRO y ATEM desde AUX 1 (mix-minus); NCR-VC-01 abierto |
| Videollamada — pantalla del aula y control del ATEM (NCR-VC-02) | **No cumple aún:** el NUC tiene un solo monitor y la salida se realimenta mostrando ATEM Software Control; el aula debe ver la videollamada y el control quedar aparte |
| Streaming abierto (ST-01…ST-04) | N/A: el requisito vigente es videollamada de la clase a otras sedes (T-05/T-07), no streaming abierto |
| Video hacia sala de entrada (Kramer → data) | Por confirmar |
| Headset del profesor | Pendiente de compra / instalación |
| Documentación as-built | Pendiente |

## Documentación

- [Bitácora de certificación](docs/bitacora-certificacion.md)
- [Auditoría de software del NUC — 2026-12-16](docs/auditoria-software-nuc-2026-12-16.md)
- [Inventario preliminar de equipos](docs/inventario-equipos.md)
- [Esquema de conexión propuesto](docs/esquema-conexion.md)

## Cómo leer la bitácora

- Estados: **NV** (no verificado), **OK** (verificado con evidencia), **FALLA** (genera NCR), **N/A**, **CERRADO** (corregido y retesteado).
- Regla: nada se considera OK hasta tener evidencia (foto, grabación, medición o captura). "No probado" = no certificado.
- Severidad de NCR: Crítica, Mayor, Menor, Observación. No se emite certificado final con NCR crítica o mayor abierta.

## Alcance

Este repositorio contiene la documentación de auditoría y certificación. No incluye credenciales, direcciones IP, seriales, SSID, configuraciones sensibles ni el informe original del instalador. Las evidencias se agregan solo cuando están saneadas y autorizadas.

## Estructura

- `docs/bitacora-certificacion.md` — matriz de verificación, registro de NCR, bitácora cronológica y próximo paso.
- `docs/auditoria-software-nuc-2026-12-16.md` — resumen público de la auditoría read-only del NUC.
