# Fraga — Company Landing Page

Official landing page for **Fraga**, built with [Nuxt](https://nuxt.com) and [Nuxt UI](https://ui.nuxt.com).

## Stack

- **Nuxt 4** — Vue framework with SSR/SSG
- **Nuxt UI** — accessible component library
- **Tailwind CSS 4** — styling
- **TypeScript** — type safety
- **pnpm** — package management

## Setup

Install dependencies:

```bash
pnpm install
```

## Development

Start the development server on `http://localhost:3000`:

```bash
pnpm dev
```

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Build for production |
| `pnpm preview` | Preview the production build locally |
| `pnpm lint` | Run ESLint |
| `pnpm typecheck` | Run TypeScript checks |

## Production

Build the application:

```bash
pnpm build
```

Preview the production build locally:

```bash
pnpm preview
```

The home route (`/`) is prerendered for fast static delivery. See the [Nuxt deployment docs](https://nuxt.com/docs/getting-started/deployment) for hosting options.

## Project structure

```
app/
  pages/          # Routes (landing page lives in index.vue)
  components/     # Shared UI components
  assets/css/     # Global styles
  app.vue         # App shell (header, footer, SEO)
  app.config.ts   # Nuxt UI theme config
nuxt.config.ts    # Nuxt configuration
```

## License

Private — © Fraga. All rights reserved.
