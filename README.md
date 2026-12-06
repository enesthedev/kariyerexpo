<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo.svg" alt="Kariyer Expo logo" width="160">
  </picture>
</p>

<h1 align="center">Kariyer Expo</h1>

<p align="center">
  Next.js 16 web app for Kariyer Expo, built with Tailwind CSS v4 and shadcn/ui.
</p>

<p align="center">
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#adding-components">Adding components</a> ·
  <a href="#project-structure">Project structure</a>
</p>

This repository is an early App Router scaffold. The home page (`app/page.tsx`) is still a placeholder. Light and dark themes follow the system setting, and you can switch between them by pressing <kbd>d</kbd> (ignored while typing in a form field or with a modifier key held).

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 16.2.6 (App Router), React 19.2.4 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4, configured in `app/globals.css` (no `tailwind.config`) |
| Components | shadcn/ui, style `base-sera`, base colour `mauve`, built on `@base-ui/react` |
| Icons | Tabler (`@tabler/icons-react`) |
| Theming | `next-themes`, class-based dark mode |
| Fonts | Inter (sans), Geist Mono (mono and headings) via `next/font/google` |
| Package manager | Bun (`bun.lock`) |
| Tooling | ESLint 9 (flat config), Prettier 3 with `prettier-plugin-tailwindcss` |

## Getting started

Install dependencies:

```bash
bun install
```

Start the dev server:

```bash
bun run dev
```

Other scripts:

```bash
bun run build      # production build
bun run start      # serve the production build (run build first)
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run format     # Prettier on all .ts/.tsx files
```

No test framework is configured yet.

This project uses Next.js 16, whose APIs and conventions differ from older versions. Read the guides bundled in `node_modules/next/dist/docs/` before changing routing, data fetching, caching, metadata or `next.config.ts`.

## Adding components

Add shadcn/ui components with:

```bash
npx shadcn@latest add button
```

They are placed in `components/ui/`. Import them through the `@/` alias:

```tsx
import { Button } from "@/components/ui/button"
```

Style with the semantic tokens (`bg-background`, `text-muted-foreground`, `bg-primary`, ...) so both themes stay correct.

## Project structure

```
app/
  layout.tsx            fonts and ThemeProvider
  page.tsx              home page (placeholder)
  globals.css           Tailwind imports and oklch design tokens for light and dark
components/
  theme-provider.tsx    next-themes wrapper and the "d" hotkey
  ui/                   shadcn/ui components
lib/utils.ts            cn helper
components.json         shadcn/ui configuration
```
