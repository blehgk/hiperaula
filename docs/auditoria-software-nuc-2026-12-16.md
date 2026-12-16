# Auditoría de software del NUC — 2026-12-16

Auditoría en modo **solo lectura** de la consola (NUC), contrastada con la bitácora del proyecto. El informe completo queda como referencia interna; esta es la versión pública saneada.

## Equipo y resultado

- Intel NUC10i3FNK, Windows 11 Enterprise, ATEM Software Control en ejecución.
- **V-05 OK:** Windows reconoce el ATEM Mini Extreme como cámara ("Blackmagic Design"), micrófono activo ("Blackmagic Design") y dispositivo de medio.

## Hallazgos

### NCR-PC-01 — Inestabilidad del kernel (Mayor; Crítica si ocurre en sesión activa)

- 4 bugchecks en 5 días (12, 15 × 2 y 16 de diciembre).
- 3 × `0x9F DRIVER_POWER_STATE_FAILURE` (dos con `SleepInProgress=6`, durante transición de suspensión).
- 1 × `0xD1 DRIVER_IRQL_NOT_LESS_OR_EQUAL` con "Controlador posiblemente relacionado: Switchers.sys" (driver USB Blackmagic 4.0.2.0; ATEM Switchers 8.10.1.0 de enero de 2023; última publicada 11.0.1 de noviembre de 2026).
- Riesgo: reinicio y pérdida de control / grabación.

### NCR-PC-02 — Suspensión y ahorro de energía (Mayor)

- Plan Equilibrado: suspensión a los 60 min en CA.
- Suspensión selectiva USB activa.
- Modern Standby S0, sin S3. Incompatible con una consola de grabación.
- Severidad elevada desde "Menor" por impacto operativo y porque desactivar la suspensión mitiga los 0x9F.

### NCR-PC-03 — Software y drivers obsoletos (Menor)

- Java 7, WinRAR 5.60, Zoom 5.13.
- BIOS de 2022 y drivers Intel 2020–2022.
- Paquetes de procedencia desconocida (investigar).
- HP Insights instalado en un equipo Intel.
- Nombre genérico del equipo.

## Otras observaciones

- **Red:** única conexión por Wi-Fi institucional (WPA2-Enterprise, perfil Público); Ethernet desconectado. Evaluar cableado para consola fija; no modificar la red institucional.
- **Video:** un solo monitor activo Samsung 1920×1080; los EDID "BMD HDMI" (NUC→ATEM) y "VM-4H2" (Kramer) no aparecen presentes; confirmar las rutas físicas.
- **Grabación:** no hay disco USB montado en el NUC (la grabación va al ATEM); V-06 sigue NV.
- **Headset del profesor:** no instalado; solo un auricular Bluetooth personal emparejado; H-01 pendiente.
- **USB desconocido fantasma (Code 45, no presente)** bajo el mismo hub del ATEM: solo vigilar.
- Todo lo que depende de operación o verificación física (T-01…T-05, A-, M-, G-02, S-01, C-01) sigue NV.

## Plan de corrección propuesto

1. **NCR-PC-02 (inmediato):** plan de energía en CA "Nunca suspender", hibernación desactivada, suspensión selectiva USB desactivada, apagado de pantalla "Nunca" (o máximo); evitar reinicios automáticos de Windows Update en horario de sesiones.
2. **NCR-PC-01:** respaldar configuración del ATEM y verificar BitLocker/clave de recuperación antes de cambios; actualizar ATEM Switchers/driver USB a la última versión estable y firmware si corresponde; luego BIOS/drivers Intel con respaldo; monitorear eventos 48–72 h y durante sesión completa; retestear.
3. **NCR-PC-03:** desinstalar/actualizar software obsoleto; retirar HP Insights; investigar paquetes desconocidos; renombrar el equipo según norma institucional.
4. **Documentación:** adjuntar el informe completo al expediente interno y re-ejecutar la auditoría read-only para cerrar las NCR.
