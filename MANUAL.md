# MANUAL — M-BRIDGE

## 1. Introducción
M-BRIDGE une 4 herramientas HTML en una suite para el FELUCCA SLOOP / FM-1. No hay instalación ni build: cada archivo es una app completa.

## 2. M-SUITE Launcher
Página de entrada con 3 tarjetas. Abre cada herramienta en pestaña nueva. Recomendado como punto de partida.

## 3. SLOOP Editor 2.8.5
- Editor completo del FM-1 en pantalla grande.
- `?mock=1` → dispositivo simulado, sin hardware.
- Backup / Restore: exporta todo el estado en un JSON `sloop-backup`.
- **Licencia GPL-3.0** — ver `LICENSES/NOTICE.md`.
- No edites el Editor sin leer su cabecera SPDX.

## 4. Mapper v1.0 (Arturia → FM-1)
- **Canales:** Tracks 1-3 en CH1-3, Track 4 / drums en CH10, FX en CH15, Remoto en CH16.
- **MIDI Learn:** pulsa Learn, mueve un control físico, queda asignado.
- **Slots:** K1–K8 (knobs) y F1–F4 (faders), cada uno con A/B. ENC con modo `abs`.
- **Mapa CC:** cada entrada define `t` (CC destino o `pc` / `null`) y `trk` (track destino o `act` = track activo).
- **Pads:** 8 pads, notas 36–43, acción `drum`.
- **Export/Import:** JSON con `app`, `version`, `savedAt`, `current`. Guarda versiones con fecha: `sloop-mapper-config-AAAA-MM-DD-HHMM.json`.

## 5. Bridge v5 (MiniLab 3 → FM-1)
- Bridge en vivo: traduce MiniLab 3 a FM-1 sin remapeo manual.
- Paneles: Entrada / Salida, canales, FX, drums GM, modo track.
- Botón Panic: corta notas colgadas (All Notes Off).
- Si un knob no responde, revisa que el canal FX (15) y el track activo coincidan.

## 6. Flujo de trabajo recomendado
1. Backup en Editor.
2. Cargar preset en Mapper.
3. Probar en Bridge.
4. Si te gusta, exportar preset y guardarlo.
5. Si no te gusta, Restore del backup.

## 7. Atajos y consejos
- Usa siempre `http://localhost` si `file://` te da problemas de permisos MIDI.
- Mantén una carpeta `backups/` local (no se sube a GitHub, está en `.gitignore`).
- Nombra tus archivos con fecha para no sobrescribir.

## 8. Glosario
- **CC:** Control Change MIDI. **PC:** Program Change. **GM:** General MIDI (mapa de drums). **Track activo (`act`):** el track seleccionado en el FM-1. **FX:** efectos, CH15.
