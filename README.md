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

Este proyecto usa Next.js con exportación estática (`output: 'export'`). El código fuente vive en `master`; `gh-pages` contiene únicamente el sitio compilado que sirve GitHub Pages.

### Ramas

| Rama | Contenido | Uso |
|---|---|---|
| `master` | `src/`, `public/`, configuración y documentación | Desarrollo y fuente de verdad |
| `gh-pages` | `index.html`, `aldia/`, `_next/`, imágenes, `CNAME`, `.nojekyll` | Artefacto estático generado por el workflow |

`gh-pages` es una rama huérfana: no comparte historial con `master` y no debe contener código fuente.

### Flujo automático

1. Trabaja y haz commit en `master`.
2. Al hacer push a `master`, `.github/workflows/deploy.yml` instala dependencias, ejecuta `pnpm build` y publica `out/` en `gh-pages`.
3. El workflow agrega `CNAME` (`jorianom.me`) y `.nojekyll`, y reemplaza el historial de `gh-pages` con un único commit (`force_orphan`).
4. GitHub Pages publica desde `gh-pages` / (root) con la opción **Deploy from a branch**.

No edites `gh-pages` a mano. Si necesitas reintentar un despliegue, usa **Re-run all jobs** en la pestaña **Actions**.

### Verificación

En **Settings → Pages** debe estar seleccionado **Deploy from a branch**, rama `gh-pages`, carpeta `/(root)`. Si se cambia la fuente a **GitHub Actions**, hay que reemplazar este workflow por uno que use las actions oficiales de Pages.
