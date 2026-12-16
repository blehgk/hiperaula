# Hiperaula

Certificación de la instalación de un sistema audiovisual para Cámara Gesell (salas de entrada y consola): revisión, corrección y certificación.

## Estado actual

| Área | Estado |
|---|---|
| Video: cámaras y control PTZ (AViPAS) | OK reportado (evidencia pendiente) |
| Multiview / monitor de consola | Observación: lazo de video del NUC (entrada 4) y vista vacía en el multiview |
| Audio de sala (micrófonos, mixer, Dome Core 240, parlantes) | En verificación |
| Audio hacia ATEM / NUC (grabación y videollamada) | Pendiente: pitido al conectar la salida REC al ATEM |
| Video hacia sala de entrada (Kramer → data) | Por confirmar |
| Headset del profesor | Pendiente de compra / instalación |
| Documentación as-built | Pendiente |

## Cómo leer la bitácora

- [Bitácora de certificación](docs/bitacora-certificacion.md)
- Estados: **NV** (no verificado), **OK** (verificado con evidencia), **FALLA** (genera NCR), **N/A**, **CERRADO** (corregido y retesteado).
- Regla: nada se considera OK hasta tener evidencia (foto, grabación, medición o captura). "No probado" = no certificado.
- Severidad de NCR: Crítica, Mayor, Menor, Observación. No se emite certificado final con NCR crítica o mayor abierta.

## Alcance

Este repositorio contiene la documentación de auditoría y certificación. No incluye credenciales, direcciones IP, seriales, configuraciones sensibles ni el informe original del instalador. Las evidencias se agregan solo cuando están saneadas y autorizadas.

## Estructura

- `docs/bitacora-certificacion.md` — matriz de verificación, registro de NCR, bitácora cronológica y próximo paso.
