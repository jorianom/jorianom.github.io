# AGENTS.md

## Ramas y despliegue

- `master` es la rama de código fuente y la fuente de verdad. Trabaja y haz commit allí.
- El despliegue es automático: cada push a `master` ejecuta `.github/workflows/nextjs.yml`, que compila con `pnpm build` y publica `out/` en GitHub Pages mediante las actions oficiales.
- GitHub Pages usa la fuente **GitHub Actions**. No hay rama de despliegue ni archivos `CNAME` o `.nojekyll` que mantener a mano.
- El dominio `jorianom.me` se configura en **Settings → Pages → Custom domain**; no lo agregues al código.
- No mezcles código fuente con el artefacto de despliegue.

## Contenido

- Escribe en español neutro y trata de "tú". Evita el voseo (`vos`, `tenés`, `podés`, `hacé`, etc.).
