# Política de Seguridad

## Versiones soportadas
| Versión | Soporte |
|---|---|
| Última en `main` | ✅ |
| Versiones antiguas / forks | ❌ Solo se corrige en `main` |

## Reportar una vulnerabilidad
**No abras un issue público.** Contacta al mantenedor por el canal privado de GitHub (Security Advisories → Report a vulnerability) o por el contacto de su perfil.

Incluye: archivo afectado, pasos para reproducir, impacto, y si afecta a Web MIDI / acceso a dispositivos.

## Alcance
Este proyecto es HTML local. No hay servidor, no hay cuentas, no hay telemetría. El riesgo principal es: un `.html` malicioso que pida acceso MIDI. **Solo ejecuta archivos de fuentes que confíes.** Revisa el código antes de abrir un fork desconocido.

## Buenas prácticas para usuarios
- Descarga solo desde este repo oficial.
- No pegues en la consola del navegador código que no entiendas.
- Haz backup del FM-1 antes de probar versiones nuevas.
