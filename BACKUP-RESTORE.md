# Backup & Restore — SLOOP / FM-1

## Regla de oro
**Backup antes de tocar. Restore solo si sabes que sobrescribe todo.**

## Backup desde el Editor
1. Conecta FM-1.
2. Exportar / Backup → se descarga un JSON.
3. Guárdalo como `SLOOP-backup-AAAA-MM-DD.json` en tu carpeta local `backups/` (no se sube a GitHub).

Formato:
```json
{"format": "sloop-backup", "version": 1, "firmware": "FELUCCA SLOOP 2.8.5", "date": "2026-11-28T23:26:03.096Z", "objects": [...]}
```
- `objects`: lista de objetos del dispositivo con `id`, `len`, `crc`, `data` (base64).
- `crc`: verifica integridad. Si el restore falla por CRC, no fuerces: repite el backup.

## Backup del Mapper
Exportar JSON desde el Mapper. Formato:
```json
{"app": "SLOOP-FM1-Mapper", "version": "1.0", "savedAt": "...", "current": {...}}
```
Guarda con fecha: `sloop-mapper-config-AAAA-MM-DD-HHMM.json`.

## Restore
1. Abre el Editor / Mapper correspondiente.
2. Importar → selecciona el JSON.
3. Verifica en pantalla que los valores son los esperados.
4. Si algo suena raro, haz Panic / All Notes Off y vuelve a cargar el backup bueno.

## Qué NO subir a GitHub
- Backups con canciones / samples privados.
- Archivos con nombres, contactos o datos personales.
- Los ejemplos en `examples/` son de demostración: úsalos como plantilla, no como tu backup real.
