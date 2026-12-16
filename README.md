# Hiperaula

Certificación de la instalación de un sistema audiovisual para Cámara Gesell (salas de entrada y consola): revisión, corrección y certificación. Alcance: dejar cámaras y audio funcionando, incluyendo videollamadas.

## Estado actual

| Área | Estado |
|---|---|
| Video: 3 cámaras (entradas 1–3), NUC (entrada 4) y control PTZ (AViPAS) | OK reportado (evidencia pendiente) |
| Windows / NUC reconoce el ATEM (V-05) | OK (auditoría de software 2026-12-16) |
| Multiview / monitor de consola | Observación: lazo de video del NUC (entrada 4) y vista vacía en el multiview |
| NUC: estabilidad, energía y software | **No certificable:** 4 bugchecks en 5 días y suspensión a los 60 min; NCR-PC-01/02/03 abiertos |
| Audio de sala (micrófonos, mixer, Dome Core 240, parlantes) | En verificación |
| Separación de audio por sala (Cámara Gesell) | Fuera de alcance / observación: el Dome Core 240 no permite mezclas independientes por zona; no se ejecuta |
| Audio hacia ATEM / NUC (grabación y videollamada) | Pendiente: pitido al conectar la salida REC al ATEM |
| Video hacia sala de entrada (Kramer → data) | Por confirmar |
| Headset del profesor | Pendiente de compra / instalación |
| Documentación as-built | Pendiente |

## Documentación

- [Bitácora de certificación](docs/bitacora-certificacion.md)
- [Auditoría de software del NUC — 2026-12-16](docs/auditoria-software-nuc-2026-12-16.md)

## Cómo leer la bitácora

- Estados: **NV** (no verificado), **OK** (verificado con evidencia), **FALLA** (genera NCR), **N/A**, **CERRADO** (corregido y retesteado).
- Regla: nada se considera OK hasta tener evidencia (foto, grabación, medición o captura). "No probado" = no certificado.
- Severidad de NCR: Crítica, Mayor, Menor, Observación. No se emite certificado final con NCR crítica o mayor abierta.

## Alcance

Este repositorio contiene la documentación de auditoría y certificación. No incluye credenciales, direcciones IP, seriales, SSID, configuraciones sensibles ni el informe original del instalador. Las evidencias se agregan solo cuando están saneadas y autorizadas.

## Estructura

- `docs/bitacora-certificacion.md` — matriz de verificación, registro de NCR, bitácora cronológica y próximo paso.
- `docs/auditoria-software-nuc-2026-12-16.md` — resumen público de la auditoría read-only del NUC.
