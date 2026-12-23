<div align="center">

# ASHISH_OS

**Interactive terminal-style engineering portfolio built with Next.js App Router, TypeScript, Tailwind CSS, and Framer Motion.**

[![License: MIT](https://img.shields.io/badge/License-MIT-00f0ff?style=flat-square)](LICENSE)
[![CI](https://github.com/ashishsinghbora/Portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/ashishsinghbora/Portfolio/actions/workflows/ci.yml)
[![Deploy](https://github.com/ashishsinghbora/Portfolio/actions/workflows/deploy.yml/badge.svg)](https://github.com/ashishsinghbora/Portfolio/actions/workflows/deploy.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16.5-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[Live Site](https://ashishsinghbora.github.io/Portfolio/) • [Commands](#interactive-commands) • [Architecture](#architecture) • [Testing](#testing--verification) • [Security](#security)

</div>

---

## Overview

**ASHISH_OS** is the source code for Ashish Singh Bora's personal portfolio site. Rather than a conventional scrolling resume, it presents projects, skills, system metadata, and photography through an interactive TTY0 terminal shell with a hybrid GUI dock.

---

## Key Features

- **Terminal Shell (`Terminal.tsx`):** Custom command parser, tab auto-completion, command history navigation (`↑` / `↓`), and input sanitization.
- **Dual Mode:** Switch between fullscreen TTY0 CLI mode and hybrid desktop components (`TopBar`, `QuickDock`, `SystemTelemetryWidget`).
- **Virtual Filesystem (`src/data/filesystem.ts`):** Browse project entries (`src/data/projects.ts`) and technical skills (`src/data/skills.ts`), opening rich case-study modals (`CaseStudyModal.tsx`).
- **Live Themes:** Switch between `cyber`, `matrix`, `dracula`, and `nord` palettes with `localStorage` persistence.
- **Visual Effects & Audio:** Optional Matrix rain canvas (`MatrixRainCanvas.tsx`), animated boot sequence (`BootSequence.tsx`), and Web Audio API sound synthesizer (`src/utils/sound.ts`) with no external audio assets.
- **Visual Archive:** Photography viewer (`PhotographyViewer.tsx`).

---

## Architecture

```mermaid
flowchart TD
    Page["src/app/page.tsx\n(Next.js App Router)"] --> Boot["BootSequence.tsx"]
    Page --> TopBar["TopBar.tsx & QuickDock.tsx"]
    Page --> Terminal["Terminal.tsx\n(Command Parser & History)"]
    Page --> Matrix["MatrixRainCanvas.tsx"]

    Terminal --> Sanitizer["src/utils/security.ts\n(Input Sanitization)"]
    Terminal --> Sound["src/utils/sound.ts\n(Web Audio Synthesizer)"]
    Terminal --> FS["src/data/filesystem.ts\n& projects.ts / skills.ts"]

    Terminal --> Neofetch["NeofetchCard.tsx"]
    Terminal --> Dir["ProjectDirectoryTable.tsx"]
    Terminal --> Skills["SkillsMatrix.tsx"]
    Terminal --> Contact["ContactCard.tsx"]
    Terminal --> Photo["PhotographyViewer.tsx"]
    Dir --> Modal["CaseStudyModal.tsx"]
```

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Framework | Next.js `^16.5.3` (App Router) | Static/prerendered portfolio routes |
| UI Library | React `^19.2.8` | Interactive terminal and modal components |
| Language | TypeScript `^7.0.2` | Strict typechecking |
| Styling | Tailwind CSS `^4.3.3`, `@tailwindcss/postcss` | Theme CSS variables (`globals.css`) |
| Motion & Icons | Framer Motion `^13.1.1`, Lucide React `^1.34.0` | Boot logs, modal transitions, UI icons |
| Unit Tests | Vitest `^4.1.11`, Testing Library, jsdom `^30.0.1` | 4 unit test suites in `src/tests/` |
| E2E Tests | Playwright `^1.62.1` | Browser verification in `e2e/` |
| CI / Deploy | GitHub Actions (`ci.yml`, `deploy.yml`) | Node 24 test + build pipeline & deployment |

---

## Project Structure

```text
Portfolio/
├── .github/workflows/
│   ├── ci.yml                  # Vitest + Next.js production build (Node 24)
│   └── deploy.yml              # GitHub Pages deployment
├── e2e/                        # Playwright end-to-end tests
├── public/                     # Static public assets
├── src/
│   ├── app/                    # globals.css, layout.tsx, page.tsx
│   ├── components/             # Terminal, BootSequence, CaseStudyModal, ContactCard,
│   │                           # MatrixRainCanvas, NeofetchCard, PhotographyViewer,
│   │                           # ProjectDirectoryTable, QuickDock, SkillsMatrix,
│   │                           # SystemTelemetryWidget, TopBar, Icons
│   ├── data/                   # filesystem.ts, projects.ts, skills.ts
│   ├── tests/                  # commandParser, historyNavigation, security, themePersistence
│   ├── types/index.ts          # Shared TypeScript interfaces
│   └── utils/                  # security.ts, sound.ts
├── next.config.ts
├── playwright.config.ts
├── vitest.config.ts
└── package.json
```

---

## Installation & Quick Start

### Prerequisites
- Node.js 24+ (matches `.github/workflows/ci.yml`)
- npm

### Local Development

```bash
git clone https://github.com/ashishsinghbora/Portfolio.git
cd Portfolio
npm ci
npm run dev
```

Open `http://localhost:3000`.

### Build & Lint

```bash
npm run build
npm run start
npm run lint
```

---

## Interactive Commands

| Command | Description |
| :--- | :--- |
| `help` | Display manual with command usage and shortcuts |
| `whoami` | Print identity details, node origin, and bio |
| `ls -la /projects/` | Render interactive virtual project directory |
| `cat <filename>` | Inspect file contents or project specification |
| `open <filename>` | Open detailed case-study modal |
| `skills` | Show technical capability matrix |
| `fetch` / `neofetch` | Display system telemetry summary and palette preview |
| `theme <name>` | Switch palette (`cyber` \| `matrix` \| `dracula` \| `nord`) |
| `contact` | Show contact card and transmission interface |
| `matrix` | Toggle Matrix rain canvas overlay |
| `audio` | Toggle Web Audio synthesized sound FX |
| `gui` / `mode` | Switch between fullscreen terminal and hybrid UI |
| `sudo` | Privilege check easter egg |
| `reboot` | Re-run boot animation sequence |

---

## Testing & Verification

```bash
# Unit & security tests (Vitest)
npm test

# Interactive watch mode
npm run test:watch

# Playwright end-to-end tests
npm run test:e2e
```

Verified locally: 4/4 Vitest test files (26/26 tests) passing and `next build` compiling cleanly on Next.js 16.5.3.

---

## Deployment

Deployment runs automatically via `.github/workflows/deploy.yml` on pushes to `main`. Verify `next.config.ts` matches your target base path if hosting under a different repository name.

---

## Security

- Client-side input sanitization and path traversal checks live in `src/utils/security.ts` and are covered by `src/tests/security.test.ts`.
- Dependencies are pinned via `package-lock.json`; Vite (`8.4.5`) / Rolldown (`1.5.1`) and Next.js (`16.5.3`) are updated past critical advisories.
- No server-side secrets or database credentials are required for the static portfolio.

---

## Contributing & License

Pull requests and issue reports are welcome at [github.com/ashishsinghbora/Portfolio](https://github.com/ashishsinghbora/Portfolio/issues).

Licensed under the [MIT License](LICENSE).
