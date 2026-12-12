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

Este proyecto usa Next.js con exportación estática (`output: 'export'`). El código fuente vive en `master` y GitHub Pages publica el sitio mediante **GitHub Actions**.

### Ramas

| Rama | Contenido | Uso |
|---|---|---|
| `master` | `src/`, `public/`, configuración y documentación | Desarrollo y fuente de verdad |

No hay rama de despliegue: el sitio compilado se guarda como artefacto temporal del workflow.

### Flujo automático

1. Trabaja y haz commit en `master`.
2. Al hacer push a `master`, `.github/workflows/nextjs.yml` instala dependencias, ejecuta `pnpm build` y publica `out/` con las actions oficiales de GitHub Pages.
3. GitHub Pages sirve el artefacto en `https://jorianom.me/`.

Si necesitas reintentar un despliegue, usa **Re-run all jobs** en la pestaña **Actions**.

### Verificación

En **Settings → Pages** la fuente debe ser **GitHub Actions**. El dominio personalizado (`jorianom.me`) se configura en esa misma pantalla y se mantiene entre despliegues.
