# Mapa MIDI — M-BRIDGE / Mapper v1.0

Fuente: `examples/sloop-mapper-config-20261128-2108.json` (config real del 2026-11-28).

## Canales
| Uso | Canal |
|---|---|
| Track 1 | CH1 |
| Track 2 | CH2 |
| Track 3 | CH3 |
| Track 4 / Drums / Pads | CH10 |
| FX | CH15 |
| Remoto | CH16 |

## Slots
| Slot | A (CC) | B (CC) |
|---|---|---|
| K1 | 74 | 86 |
| K2 | 71 | 87 |
| K3 | 76 | 89 |
| K4 | 77 | 90 |
| K5 | 93 | 110 |
| K6 | 18 | 111 |
| K7 | 19 | 116 |
| K8 | 16 | 117 |
| F1 | 82 | 14 |
| F2 | 83 | 15 |
| F3 | 85 | 30 |
| F4 | 17 | 31 |
| ENC | — | — (modo `abs`) |

## Mapeo CC → Track (extracto)
`map[CC] = { t: CC destino, trk: track }`. `trk: "act"` = track activo. `t: "pc"` = Program Change. `t: null` = sin asignar / bloqueado.

| CC entrada | Destino | Track |
|---|---|---|
| 9 | pc | act |
| 14 | 91 | 1 |
| 15 | 91 | 2 |
| 16 | 75 | act |
| 17 | 7 | 4 |
| 18 | 91 | act |
| 19 | 94 | act |
| 30 | 91 | 3 |
| 31 | 91 | 4 |
| 71 | 71 | act |
| 74 | 74 | act |
| 76 | 73 | act |
| 77 | 72 | act |
| 82 | 7 | 1 |
| 83 | 7 | 2 |
| 85 | 7 | 3 |
| 86 | 5 | act |
| 87 | 10 | act |
| 89 | 11 | act |
| 90 | 7 | act |
| 93 | 93 | act |

> CCs 110, 111, 114–117 aparecen con `t: null` (reservados / sin asignar) en esta config.

## Pads
8 pads, notas MIDI 36–43, acción `drum`, canal CH10, mapa `gm`.

## Program / Bank
`prog: {1:0, 2:0, 3:0, 4:0, 5:127}`, `bank: {1:0, 2:0, 3:0, 4:0, 5:0}`, `progSent: {3:true, 5:true}` en la config de ejemplo.

## Cómo cambiarlo
Edita en el Mapper con MIDI Learn, o edita el JSON y vuelve a importarlo. No edites el JSON a mano si no sabes qué CC es cada uno: mejor Learn + Export.
