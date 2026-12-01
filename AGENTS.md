# AGENTS.md

## Ramas y despliegue

- `master` es la rama de código fuente y la fuente de verdad. Trabaja y haz commit allí.
- `gh-pages` contiene únicamente el sitio estático generado por `pnpm build` (el contenido de `out/`) en la raíz. No agregues `src/`, `public/`, `package.json` ni configuración a esa rama.
- No hagas `git add -A` en `gh-pages`: esa rama no tiene `.gitignore` y agregaría `node_modules/`, `.next/`, `out/` y otros artefactos locales.
- Para actualizar `gh-pages`, usa un worktree separado y conserva `CNAME` y `.nojekyll`.
- Antes de publicar, confirma en **Settings → Pages** si GitHub Pages usa **GitHub Actions** o **Deploy from a branch**. Si usa Actions, el push a `master` es suficiente.
- No mezcles código fuente con el artefacto de despliegue.

## Contenido

- Escribe en español neutro y trata de "tú". Evita el voseo (`vos`, `tenés`, `podés`, `hacé`, etc.).
