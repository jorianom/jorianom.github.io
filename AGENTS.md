# AGENTS.md

## Ramas y despliegue

- `master` es la rama de código fuente y la fuente de verdad. Trabaja y haz commit allí.
- El despliegue es automático: cada push a `master` ejecuta `.github/workflows/deploy.yml`, que compila con `pnpm build` y publica `out/` en `gh-pages`.
- `gh-pages` contiene únicamente el sitio estático generado. No lo edites a mano ni agregues `src/`, `public/`, `package.json` o configuración.
- No hagas `git add -A` en `gh-pages`: esa rama no tiene `.gitignore` y agregaría `node_modules/`, `.next/`, `out/` y otros artefactos locales.
- GitHub Pages publica desde `gh-pages` / (root) con **Deploy from a branch**. No cambies la fuente a GitHub Actions sin adaptar el workflow.
- No mezcles código fuente con el artefacto de despliegue.

## Contenido

- Escribe en español neutro y trata de "tú". Evita el voseo (`vos`, `tenés`, `podés`, `hacé`, etc.).
