# Changelog

All notable changes to the portfolio site are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [1.2.4] — 2026-12-24

### Changed
- Contact: reworded the line under the heading

---

## [1.2.3] — 2026-12-19

### Changed
- CI: the deploy build moves from Node 22 to Node 26, pinned to 26.15.1 in `.nvmrc`. 26.15.1 is the first 26.x release with the fix for CVE-2026-143945 (`JSON.parse`)

---

## [1.2.2] — 2026-12-19

### Changed
- Work (TATA 1mg, SDE III): the catalog line is now PULSE (live multi-agent catalog creation and audit; Tata InnoVista 2026), moved to second position

---

## [1.2.1] — 2026-12-17

### Fixed
- About: education card CGPA corrected from 9.26 to 9.17 (matches LinkedIn and the corrected résumé)

---

## [1.2.0] — 2026-12-12

### Added
- Link preview card: `public/og-image.png` (1200×630), with its source in `scripts/og-image.html`, plus `og:image` and `twitter:image` tags so shared links show an image
- `og:site_name`, `og:image:alt`, a canonical link, and Twitter title/description tags
- JSON-LD `Person` structured data (name, role, employer, profile links) so search engines can tell this site's owner apart from other people with the same name
- `<noscript>` fallback with a plain-HTML summary and links, for crawlers and visitors without JavaScript

### Changed
- Positioning aligned to "Senior Software Engineer · AI agents & developer platforms" across the page title, meta descriptions, hero label and tagline, and the About heading and intro

---

## [1.1.6] — 2026-12-12

### Fixed
- About: role label "SDE 3" → "SDE III" (missed in the 1.1.0 standardisation)
- Work (TATA 1mg, SDE II): removed "30× faster third-party integrations" from the Care Plan & Loyalty line; the 30× applies only to the SDE I partner-onboarding system
- Work (TATA 1mg): hero metric "30%+ engineering throughput" replaced with the paper's measured "31.8% shorter PR review cycles" (arXiv:2509.19708)

---

## [1.1.5] — 2026-12-12

### Fixed
- About: education card read "IIT Kalyani"; corrected to "IIIT Kalyani" (Indian Institute of Information Technology, Kalyani)

---

## [1.1.4] — 2026-11-28

### Fixed
- WorkCard: card style typed as framer-motion `MotionStyle`, fixing the CI type error (`CSSProperties` not assignable to `MotionStyle`)

---

## [1.1.3] — 2026-11-28

### Changed
- CI: `actions/checkout` and `actions/setup-node` bumped to v5

---

## [1.1.2] — 2026-11-28

### Fixed
- Hero: résumé variant dropdown no longer clipped at the section's bottom edge
- Hero: name sized down to fit narrow viewports; descenders no longer cut off
- Added missing `favicon.svg`
- Removed unused local résumé PDF (served from GitHub Releases)

---

## [1.1.1] — 2026-07-19

### Fixed
- Hero: replaced single download button with split button + variant picker dropdown
- All 4 résumé variants (1-page/2-page × classic/modern) now accessible from the Hero CTA
- Dropdown closes on outside click or variant selection

---

## [1.1.0] — 2026-07-19

### Added
- `ResumeVariant` interface in `src/types/index.ts`
- `resumeVariants: ResumeVariant[]` field on `PortfolioMeta` type
- 4 resume download variants in `META` (all served from GitHub Releases CDN):
  - `1-Page · Modern` — Roboto, best for human readers
  - `1-Page · Classic` — Default font, ATS optimised
  - `2-Page CV · Modern` — Roboto, full detail
  - `2-Page CV · Classic` — Default font, ATS optimised

### Fixed
- Tata 1mg SDE III period corrected: `Apr 2024 – Present` → `Apr 2026 – Present`
- Added missing SDE II timeline entry (`Apr 2024 – Apr 2026`) with correct highlights
  (DeputyDev launch, payments refactor, Care Plan 6× adoption)
- SDE I now has its own timeline entry (`Oct 2022 – Apr 2024`)
- Role label standardised: `SDE 3` → `SDE III`
- `resumeUrl` migrated from local static file (`/downloads/satyamtg_resume.pdf`)
  to GitHub Releases CDN (`releases/latest/download/resume-modern.pdf`)

---

## [1.0.0] — 2026-07

- Initial portfolio release: M3 Expressive design, Vite/React/GSAP, particle wave hero,
  work timeline, projects, contact section.