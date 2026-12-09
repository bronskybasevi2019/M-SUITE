# Contribuir a M-BRIDGE

Gracias por querer mejorar M-BRIDGE. Es un proyecto pequeño, de HTML puro: no hay build, no hay dependencias.

## Cómo contribuir
1. Haz fork, crea una rama: `feat/mi-mejora` o `fix/mi-bug`.
2. Edita solo lo necesario. Mantén el estilo: un solo `.html`, sin librerías externas, tema Lavanda.
3. Prueba en Chrome/Edge con hardware real o con `?mock=1` en el Editor.
4. Abre un Pull Request con: qué cambia, qué hardware/firmware probaste, capturas si hay UI.

## Presets y mapeos
- Van en `presets/` como JSON + una línea en `presets/README.md`: controlador, firmware, fecha, autor.
- No subas backups con datos personales, nombres de canciones privadas o samples con copyright.

## Reglas de licencia — importante
- **No relicencies el Editor.** `sloop-editor-2.8.5-neumorphic_2.html` es GPL-3.0. Tus cambios a ese archivo son GPL-3.0.
- Tu código nuevo en Launcher / Mapper / Bridge es MIT.
- Si añades código de terceros, indica licencia y autor en el PR y en `LICENSES/NOTICE.md`.

## Estilo
- Español en UI y docs (el proyecto nació en español). Se aceptan PRs de traducción en `docs/` con sufijo `-en.md`.
- Sin `console.log` de depuración, sin URLs de tracking, sin librerías CDN.

## Reportar bugs
Usa la plantilla de Bug Report. Incluye: navegador + versión, OS, archivo implicado, pasos, qué esperabas / qué pasó, y si usas `file://` o `http://localhost`.
