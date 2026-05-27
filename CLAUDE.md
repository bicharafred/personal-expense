# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start dev server (Turbopack, http://localhost:3000)
npm run build    # Production build (Turbopack)
npm run start    # Start production server (requires build first)
npm run lint     # Run ESLint
```

There is no test runner configured yet.

## Stack

- **Next.js 16.2.6** — App Router only; Pages Router is not used
- **React 19.2.4**
- **TypeScript** (strict mode; path alias `@/*` → project root)
- **Tailwind CSS v4** — configured via PostCSS (`@tailwindcss/postcss`); there is no `tailwind.config.js`
- **ESLint 9** — flat config (`eslint.config.mjs`), includes `next/core-web-vitals` + `next/typescript`

## Architecture

```
app/
  layout.tsx   # Root layout: Geist fonts, global CSS, <html>/<body>
  page.tsx     # Home page (Server Component by default)
  globals.css  # Global styles + Tailwind base
public/        # Static assets served at /
```

All pages and layouts are **Server Components by default**. Add `'use client'` only when you need interactivity, browser APIs, or hooks.

## Next.js 16 Breaking Changes

**Always read** `node_modules/next/dist/docs/` before writing code that touches routing, caching, data fetching, or middleware. Key changes from prior versions:

### Async Request APIs (fully removed sync fallback)
`cookies()`, `headers()`, `draftMode()`, `params`, and `searchParams` are **async-only**. Synchronous access no longer works.

```tsx
// ✅ Correct
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
}

// ❌ Wrong — synchronous params no longer supported
export default function Page({ params }: { params: { id: string } }) {
  const { id } = params
}
```

Run `npx next typegen` to auto-generate `PageProps`, `LayoutProps`, and `RouteContext` type helpers.

### Turbopack is now the default bundler
Both `next dev` and `next build` use Turbopack. Custom `webpack` config in `next.config.ts` will cause the build to fail. To opt out: `next build --webpack`.

### No `middleware.ts` — use `proxy.ts`
The middleware file convention has been renamed. Use `proxy.ts` (or `proxy.js`) at the project root instead of `middleware.ts`.

### `turbopack` config moved to top-level
```ts
// next.config.ts
const nextConfig: NextConfig = {
  turbopack: { /* options */ },   // ✅ top-level in v16
  // experimental: { turbopack: {} }  ❌ removed
}
```
