# Guitrix (preparado para GitHub)

Este repositorio está estructurado para continuar el desarrollo y publicar una demo con **GitHub Pages**.

## Estructura
```
/src   → Código fuente (HTML/JS/CSS, assets)
/docs  → Build publicada por GitHub Pages (se sirve desde aquí)
```
> Nota: `docs/index.html` redirige a `menu.html` (si existe). Si tu entrada es otra, cámbiala en `docs/index.html`.

## Publicación con GitHub Pages
1. Sube este repo a GitHub.
2. Ve a **Settings → Pages** y elige **Source: Deploy from a branch** y **Branch: main /docs**.
3. Guarda. GitHub publicará en una URL tipo `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## PWA / Service Worker
- Si usas `sw.js`, recuerda **subir la versión de caché** (p.ej. `CACHE = 'v3'`) cuando hagas un release, para que los usuarios vean los cambios.
- Al publicar bajo `/docs`, procura usar **rutas relativas** (ej. `./fondos/...`) para que el scope del service worker sea correcto.

## Git LFS (archivos grandes)
Si tienes audios `.m4a`/`.mp3` o imágenes muy pesadas, considera activar **Git LFS**:
```
git lfs install
git lfs track "*.m4a"
git add .gitattributes
git commit -m "chore: track audio con LFS"
```
> Ojo: LFS tiene cuotas en GitHub Free.

## Flujo recomendado
- Trabaja en ramas (`dev`, `feature/escala`, etc.).
- Mantén `main` como rama estable.
- Usa *Releases* y *Tags* para marcar versiones jugables.

---

© sandbox – Preparado automáticamente para GitHub.
