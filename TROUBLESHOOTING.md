# Troubleshooting — M-BRIDGE

## No aparece ningún dispositivo MIDI
- Usa Chrome/Edge escritorio. Firefox/Safari no soportan Web MIDI.
- Permite MIDI en el candado de la barra de direcciones.
- Prueba `http://localhost:8000` en vez de `file://`.
- Desconecta y reconecta USB, recarga la página.

## El navegador no pide permiso MIDI
- Ya lo diste o lo denegaste antes. Revisa permisos del sitio → MIDI → Permitir.
- Prueba en ventana de incógnito para descartar extensiones.

## Muevo un knob y no pasa nada
- ¿Entrada = MiniLab 3 y Salida = FM-1? ¿Canal correcto?
- ¿Track activo es el que crees? Prueba con `trk: act` y cambia de track en el FM-1.
- ¿FX en CH15? Si `fxOff` está activo, los FX no responderán.
- Haz MIDI Learn de nuevo y Exporta.

## Notas colgadas / sonido que no para
- Botón Panic en el Bridge (All Notes Off).
- Cambia de track y vuelve.
- Si persiste, reinicia FM-1 y recarga backup.

## El Editor no carga / pantalla en blanco
- Abre la consola (F12) y mira el error.
- Prueba `?mock=1` para ver si es problema de hardware o del archivo.
- No abras el Editor desde un iframe o visor raro: ábrelo directo.

## El restore falla / CRC
- No edites el JSON de backup a mano.
- Repite el backup desde el dispositivo y vuelve a intentar.
- Comprueba que el firmware coincide (referencia: FELUCCA SLOOP 2.8.5).

## Sigo atascado
Abre un Bug Report con navegador, OS, archivo, pasos y captura de consola.
