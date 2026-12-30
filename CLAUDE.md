# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is a platform for playing games online and competing for the highest score. The README and the UI copy are in Spanish.

The app is still the untouched Create Next App scaffold (`app/`). The product to build is described by the prototype in `references/templates/`.

## Workflow

The project follows Spec Driven Design, based on the `/spec` and `/spec-impl` skills from https://github.com/Klerith/fernando-skills (install with `npx skills@latest add Klerith/fernando-skills`).

## Commands

```bash
npm run dev                  # dev server on http://localhost:3000
npm run build                # production build
npm run start                # serve the production build
npm run lint                 # ESLint (flat config)
npx eslint app               # lint only the application code
npx next typegen             # regenerate route types (PageProps, LayoutProps)
npx tsc --noEmit             # type check
```

There is no test runner or test script.

`npm run lint` currently fails because it also lints the prototype in `references/`, which relies on browser globals. Use `npx eslint app` to check application code.

## Stack and configuration

- Next.js 16 (App Router) and React 19. `@/*` resolves to the repository root.
- `next.config.ts` enables `cacheComponents` and `partialPrefetching`. This changes how pages must be written:
  - Data fetching is dynamic by default; caching is opt-in with `"use cache"`, `cacheLife` and `cacheTag`.
  - The `runtime` route segment config is not supported.
  - Routes are kept mounted in a hidden `<Activity>` on client navigation, so component state survives leaving and returning to a page, while effects are cleaned up and re-run. This matters for game loops, timers, modals and forms.
- Tailwind CSS 4 runs through the `@tailwindcss/turbopack` loader declared in `next.config.ts`. There is no PostCSS or `tailwind.config` file; theme tokens are defined with `@theme` in `app/globals.css`.

## Reference prototype (`references/templates/`)

A standalone React 18 + in-browser Babel app: open `Arcade Vault.html` through a static server. It is a design and behavior reference, not code to import: components share globals through `window`, and routing is a JSON object stored in the URL hash.

Screens (`app.jsx` holds the route switch and the shared state):

| Route name | File | Screen |
| --- | --- | --- |
| `biblioteca` | `biblioteca.jsx` | Game library with search and category filter (home) |
| `detalle` | `detalle.jsx` | Game detail and its top scores |
| `player` | `reproductor.jsx` | Game player: HUD, pause, game over, score saving |
| `auth` | `auth.jsx` | Sign in / sign up |
| `salon` | `salon.jsx` | Hall of Fame, one leaderboard per game |

Everything behind those screens is mocked:

- `data.jsx` has the game catalog, the categories and `seededScores()`, which generates fake leaderboards.
- The session (`av_user`) and saved scores (`av_scores`) live in `localStorage`. Saved scores are never read back into the leaderboards.
- The player does not run a real game; the score increases on a timer.

`styles.css` defines the visual identity (neon on dark, CRT and scanline effects, color tokens as CSS variables, and the fonts Press Start 2P, JetBrains Mono and Courier Prime). Keep it as the source of truth when porting screens.
