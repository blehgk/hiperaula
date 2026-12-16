# Hiperaula — agent notes

Project: installation certification of an audiovisual system for a normal classroom that also transmits classes by video call to other campuses (Hiperaula; entrance room and console room). The room is no longer a Cámara Gesell. Scope: cameras and audio working; remote sites see and hear the class (cameras and mics via ATEM) and the classroom hears remote sites through the room speakers. Open streaming (ST-01..ST-04) is N/A unless requested; the requirement is video calls (T-05/T-07).

## Layout

- `README.md` — public status summary.
- `docs/bitacora-certificacion.md` — public, sanitized certification log (matrix, NCRs, chronological log, next step).
- `docs/auditoria-software-nuc-2026-12-16.md` — public, sanitized summary of the read-only NUC software audit.
- `interno/` — git-ignored working data: full working log (`bitacora-certificacion.md`), installer's status PDF, `evidencias/` (photos, reports, screenshots), and the full NUC audit report when copied here.

## Working rules

- Nothing is **OK** without evidence (photo, recording, measurement, screenshot). Use states NV / OK / FALLA / N/A / CERRADO.
- Record the "as-found" state before changing anything.
- Do not publish credentials, IP addresses, serial numbers, Wi-Fi SSIDs, local machine paths, or institutional network details. The public copy must be sanitized.
- Do not issue final certification while critical or major NCRs remain open.
- The public copy under `docs/` is generated from `interno/bitacora-certificacion.md` by replacing internal names/paths; keep both in sync after every update.
- Update both logs and the README status table after each field session.
- Commit messages: Conventional Commits in English, no AI attribution.
