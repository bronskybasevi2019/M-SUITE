# M-SUITE — Suite de edición y gestión del FM1 M-VAVE desde Chrome

> Editor, mapeador MIDI y bridge para el **FM1 M-VAVE / FELUCCA SLOOP**, directamente desde el navegador.
> Sin instalar nada. Sin build. Sin servidor. Solo abre el Launcher en Chrome.

[M-SUITE](cover.jpg)

[[License: MIT (código propio)](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[[Editor: GPL-3.0](https://img.shields.io/badge/Editor-GPL--3.0-blue.svg)](GPL-3.0.txt)
[[Web MIDI](https://img.shields.io/badge/Web--MIDI-Chrome%20%2F%20Edge-purple.svg)](#requisitos)
[[100% HTML](https://img.shields.io/badge/100%25-HTML%20%2F%20JS-green.svg)](#cómo-usarlo)

---

## ¿Qué es M-SUITE?

**M-SUITE** es la suite que faltaba entre tu controlador MIDI y el FM1:

- Tienes un **FM1 M-VAVE** y quieres editarlo en pantalla grande.
- Tienes un **Arturia MiniLab 3** y quieres que sus knobs, faders y pads controlen el FM1.
- No quieres instalar DAWs, drivers raros ni programas pesados.

Pues esto es eso: **4 archivos HTML que abres en Chrome y a tocar.**

| App | Archivo | Para qué sirve |
|---|---|---|
| **M-SUITE Launcher** | `M-SUITE-Launcher.html` | Página de entrada. Abre las 3 herramientas. **Empieza aquí.** |
| **SLOOP Editor 2.8.5** | `sloop-editor-2.8.5-neumorphic_2.html` | Editor completo del FM1: pistas, parámetros, backup / restore. ⚠️ Ver [licencia](#licencia). |
| **SLOOP · Arturia → FM-1 Mapper v1.0** | `sloop-arturia-mapper-v1.0-neumorphic.html` | Mapea knobs, faders, pads y teclas de tu Arturia a CCs del FM1. MIDI Learn, presets, export/import JSON. |
| **MiniLab 3 → FM-1 Bridge v5** | `minilab3-fm1-bridge-v5-neumorphic.html` | Bridge en vivo MiniLab 3 → FM1: canales, FX, drums GM, modo track. |

Tema visual unificado: **Neumorphic · Lavanda**.

El resto de programas MIDI son de aplicación universal, y el mapeado está pensado para **ARTURIA MINILAB**.

---

## Cómo usarlo (2 minutos)

### 1. Requisitos.

- **Navegador con Web MIDI:** Google Chrome o Microsoft Edge (escritorio). Firefox / Safari **no** soportan Web MIDI.
- **Todos los archivos en la misma carpeta.** Así de simple. El Launcher espera encontrar los demás HTML a su lado.
- **Conexión MIDI:** FM1 por USB-MIDI + tu controlador (p. ej. Arturia MiniLab 3).
- Opcional: `?mock=1` en el Editor para probar sin hardware (dispositivo simulado).

### 2. Abrir

```text
1. Descarga este repo (Code → Download ZIP) o haz git clone
2. Descomprímelo en una carpeta
3. Doble clic en: M-SUITE-Launcher.html
```

O con servidor local, si tu navegador pone pegas con `file://`:

```bash
python3 -m http.server 8000
# → http://localhost:8000/M-SUITE-Launcher.html
```

### 3. Flujo recomendado

1. Abre el **Launcher**.
2. Abre el **Editor** → conecta el FM1 → haz un **Backup** antes de tocar nada.
3. Abre el **Mapper** → conecta MiniLab 3 + FM1 → carga `sloop-mapper-config-20261128-2108.json` o haz MIDI Learn.
4. Abre el **Bridge v5** para tocar en vivo.
5. Guarda tu mapeo: **Exportar JSON**.

> 📖 Manual completo paso a paso: [`MANUAL.md`](MANUAL.md)

---

## Archivos de este repo

```text
M-SUITE/
├── M-SUITE-Launcher.html                  # ← EMPIEZA AQUÍ
├── sloop-editor-2.8.5-neumorphic_2.html   # Editor (GPL-3.0)
├── sloop-arturia-mapper-v1.0-neumorphic.html
├── minilab3-fm1-bridge-v5-neumorphic.html
├── README.md                              # Este archivo
├── LICENSE                                # MIT — código propio M-SUITE
├── GPL-3.0.txt                            # Texto GPL-3.0 (Editor)
├── NOTICE.md                              # Quién es quién en licencias
├── MANUAL.md                              # Manual de usuario completo
├── QUICKSTART.md                          # Guía en 10 minutos
├── MIDI-MAP.md                            # Mapa MIDI / CCs / canales
├── BACKUP-RESTORE.md                      # Backup, restore y formato
├── TROUBLESHOOTING.md                     # Problemas frecuentes
├── CONTRIBUTING.md / CODE_OF_CONDUCT.md / SECURITY.md / CHANGELOG.md
├── SLOOP-backup-2026-11-28.json          # Ejemplo de backup
├── sloop-mapper-config-20261128-2108.json # Ejemplo de config del Mapper
└── cover.jpg                              # Portada
```

---

## Configuración MIDI por defecto (Mapper v1.0)

Del ejemplo real `sloop-mapper-config-20261128-2108.json`:

| Concepto | Valor |
|---|---|
| Canales de pista | Track 1 → CH1, 2 → CH2, 3 → CH3, 4 → CH10 (drums) |
| Canal remoto | CH16 |
| Canal FX | CH15 |
| Canal pads | CH10 |
| Mapa de drums | GM (`gm`) |
| Modo teclado | `track` |
| Pads | Notas 36–43 → drums |

Detalle completo de CCs, slots K1–K8 / F1–F4 y pads: [`MIDI-MAP.md`](MIDI-MAP.md)

---

## Backup / Restore

- **Formato backup:** `{"format":"sloop-backup","version":1,"firmware":"FELUCCA SLOOP 2.8.5",...}`
- **Formato mapper:** `{"app":"SLOOP-FM1-Mapper","version":"1.0",...}`
- **Regla de oro:** haz backup antes de cada sesión. El restore sobrescribe.
- Guía completa: [`BACKUP-RESTORE.md`](BACKUP-RESTORE.md)

---

## Licencia — léelo antes de redistribuir

Este repo tiene **dos licencias**:

| Parte | Licencia | Archivo |
|---|---|---|
| **Tu código M-SUITE**: Launcher, Mapper v1.0, Bridge v5, docs, ejemplos | **MIT** | [`LICENSE`](LICENSE) |
| **SLOOP Editor 2.8.5** (basado en el editor de Hügelton) | **GPL-3.0-only** | [`GPL-3.0.txt`](GPL-3.0.txt) + [`NOTICE.md`](NOTICE.md) |

**No puedes relicenciar el Editor como MIT.** Si modificas el Editor, tu modificación sigue siendo GPL-3.0. El resto del proyecto sí es MIT.

> Autoría del Editor original: © 2026 Leo Kuroshita (@kurogedelic), Hügelton Instruments — según cabecera del propio archivo.

---

## Contribuir

¿Tienes un preset, un mapeo, una traducción o una mejora? Lee [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Problemas / dudas

¿Algo no suena? Mira primero [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) y luego abre un Issue en este repo con: navegador, archivo implicado, controlador y firmware del FM1.

## Seguridad

Si encuentras una vulnerabilidad, **no abras un issue público**. Sigue [`SECURITY.md`](SECURITY.md).

## Changelog

Ver [`CHANGELOG.md`](CHANGELOG.md).

---

Hecho con 💜 en Terrassa, por [@bronskybasevi2019](https://github.com/bronskybasevi2019) — para tocar, no para pelearse con menús.
