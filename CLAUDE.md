# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev        # Start dev server with HMR
npm run build      # Type-check (tsc -b) then build for production
npm run lint       # Run ESLint
npm run preview    # Preview production build locally
```

## Architecture

This is a freshly scaffolded Vite + React 19 + TypeScript app with Tailwind CSS v4.

**Styling:** Tailwind CSS v4 is configured via the `@tailwindcss/vite` plugin (in `vite.config.ts`) — no `tailwind.config.*` file is used. The `@import "tailwindcss"` directive lives at the top of `src/index.css`. Component-scoped styles go in `src/App.css`.

**TypeScript:** Split config — `tsconfig.app.json` covers `src/`, `tsconfig.node.json` covers Vite config files. `tsconfig.json` references both.

**Entry points:** `index.html` → `src/main.tsx` → `src/App.tsx`.

**SVG icons:** Served as a sprite sheet from `public/icons.svg`, referenced via `<use href="/icons.svg#icon-id">`.
