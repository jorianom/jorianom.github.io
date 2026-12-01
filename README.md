This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Despliegue en GitHub Pages

Este proyecto usa Next.js con exportación estática (`output: 'export'`). El código fuente vive en `master`; el sitio compilado se publica desde `gh-pages` o mediante GitHub Actions.

### Ramas

| Rama | Contenido | Uso |
|---|---|---|
| `master` | `src/`, `public/`, configuración y documentación | Desarrollo y fuente de verdad |
| `gh-pages` | `index.html`, `aldia/`, `_next/`, imágenes, `CNAME`, `.nojekyll` | Artefacto estático para GitHub Pages |

`gh-pages` es una rama huérfana: no comparte historial con `master` y no debe contener código fuente. Al cambiar a esa rama, el directorio de trabajo muestra solo el sitio compilado; esto es normal.

### Flujo recomendado: GitHub Actions

1. Trabaja y haz commit en `master`.
2. Al hacer push a `master`, el workflow `.github/workflows/nextjs.yml` ejecuta `pnpm build` y publica `out/` en GitHub Pages.
3. No edites `gh-pages` manualmente si Pages está configurado con GitHub Actions.

### Flujo manual: rama `gh-pages`

Úsalo solo si GitHub Pages está configurado como "Deploy from a branch" y la rama seleccionada es `gh-pages`.

1. En `master`, ejecuta `pnpm build`.
2. Crea o usa un worktree de `gh-pages` (no cambies de rama en el directorio principal).
3. Reemplaza el contenido del worktree con `out/`, conservando `CNAME` y `.nojekyll`.
4. Haz commit y push en `gh-pages`.

No ejecutes `git add -A` dentro de `gh-pages`: esa rama no tiene `.gitignore` y agregaría `node_modules/`, `.next/`, `out/` y otros artefactos locales.

### Verificación

En GitHub, revisa **Settings → Pages**. Allí se ve si la publicación usa **GitHub Actions** o **Deploy from a branch**. Esa configuración define cuál de los dos flujos es el activo.
