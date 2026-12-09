# Cómo subir M-BRIDGE a GitHub (paso a paso)

## 1. Crea el repo en GitHub
- github.com → New repository → Nombre: `M-BRIDGE` (o `m-bridge`)
- Descripción: `Suite de edición y sampleado para FM1 — Editor, Mapper y Bridge Web MIDI`
- Público / Privado: tú eliges. Público si quieres compartir presets.
- **No** marques "Add README" (ya lo tienes aquí). Crea vacío.

## 2. Copia ESTA carpeta como contenido del repo
Esta carpeta `m-bridge-github/` YA es la raíz del repo. Añade a su lado tus 4 HTML:
```
M-SUITE-Launcher.html
sloop-editor-2.8.5-neumorphic_2.html
sloop-arturia-mapper-v1.0-neumorphic.html
minilab3-fm1-bridge-v5-neumorphic.html
```

## 3. Sube desde terminal (en la carpeta del repo)
```bash
git init
git add .
git commit -m "M-BRIDGE v1.0: Launcher, Mapper, Bridge + docs (Editor GPL-3.0)"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/M-BRIDGE.git
git push -u origin main
```

## 4. Después de subir
1. Sustituye `LICENSES/GPL-3.0.txt` por el texto oficial de https://www.gnu.org/licenses/gpl-3.0.txt
2. En GitHub → Settings → About → añade Topics: `webmidi`, `midi`, `sloop`, `fm1`, `arturia`, `minilab`
3. Activa GitHub Pages (opcional): Settings → Pages → Deploy from branch `main` → `/ (root)`. Así el Launcher será una web.
   Ojo: Pages sirve HTML estático, perfecto para este proyecto.

## 5. Qué NO subir
- Tu carpeta `backups/` personal (está en .gitignore).
- Samples / canciones con copyright.
