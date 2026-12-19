# satyamtg.github.io

Personal portfolio site for Satyam Kumar, a software engineer. Single-page app with a particle-wave hero, work timeline, projects, and contact section.

## Stack

- Vite + React 18 + TypeScript
- Three.js via `@react-three/fiber` and `@react-three/drei` (hero particle field)
- Framer Motion and GSAP for animation, Lenis for smooth scrolling
- Tailwind CSS 3

## Getting started

Requires Node 26.15.1 or newer (pinned in `.nvmrc`; earlier 26.x releases have a critical `JSON.parse` flaw) and Yarn (Berry, see `.yarnrc.yml`).

```bash
yarn install
yarn dev          # local dev server at http://localhost:5173
```

## Scripts

| Command          | What it does                              |
| ---------------- | ----------------------------------------- |
| `yarn dev`       | Start the Vite dev server                 |
| `yarn typecheck` | Run `tsc --noEmit`                        |
| `yarn build`     | Type-check with `tsc -b`, then build to `dist/` |
| `yarn preview`   | Serve the production build locally        |

## Project layout

```
src/
  components/
    layout/            page shell, cursor, smooth scroll
    sections/          Hero, Work, Projects, About, Contact
    ui/                shared primitives (buttons, labels, metric cards)
  data/portfolio.ts    all site content and resume links
  hooks/, lib/         shared hooks and helpers
  types/index.ts       shared TypeScript types
public/                static assets (favicon)
```

Content lives in `src/data/portfolio.ts`. Edit it there rather than in components.

## Resume

Résumé PDFs are not stored in the repo. The download buttons link to the latest GitHub Release assets (`resume-modern.pdf` and the other variants). Upload new PDFs to a release with the same file names to update them without a code change.

## Link preview image

`public/og-image.png` (1200×630) is the card shown when the site is shared on LinkedIn, X or Slack. Its source is `scripts/og-image.html`, and the command to regenerate it is in that file's header. After changing it, re-scrape the page with LinkedIn's Post Inspector, because platforms cache previews.

## Deployment

Pushes to `master` run `.github/workflows/deploy.yml`, which type-checks, builds, and publishes `dist/` to GitHub Pages.

## Versioning

Versions follow [Semantic Versioning](https://semver.org/). Every change is recorded in [CHANGELOG.md](CHANGELOG.md), and `package.json` is bumped with each release.
