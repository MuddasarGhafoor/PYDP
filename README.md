<div align="center">

<img src="src/app/icon.svg" alt="PYDP logo" width="96" />

# PYDP - Pakistan Youth Diplomacy & Policy Pathways

A learning and policy-development platform that helps students discover opportunities, build research and writing skills, develop policy briefs, and track feedback and progress.

[![Live Demo](https://img.shields.io/badge/Live_Demo-pydp.vercel.app-168C83?style=for-the-badge&logo=vercel&logoColor=white)](https://pydp.vercel.app/)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-168C83)](LICENSE)

**Discover → Learn → Develop → Submit → Review → Revise → Portfolio**

</div>

<p align="center">
  <img src="docs/screenshots/home.png" alt="PYDP home page" width="100%" />
</p>

| Opportunity Map | Learning Hub |
| :---: | :---: |
| ![Opportunity Map](docs/screenshots/opportunities.png) | ![Learning Hub](docs/screenshots/learning.png) |
| **Policy Lab** | **Submission** |
| ![Policy Lab](docs/screenshots/policy-lab.png) | ![Submission page](docs/screenshots/submit.png) |
| **Mentor Connect** | **My Portfolio** |
| ![Mentor Connect](docs/screenshots/mentors.png) | ![My Portfolio](docs/screenshots/portfolio.png) |

## Table of contents

- [About](#about)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Application routes](#application-routes)
- [Interface and accessibility](#interface-and-accessibility)
- [Data and persistence](#data-and-persistence)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Development checks](#development-checks)
- [Deployment](#deployment)
- [Demo notice and current scope](#demo-notice-and-current-scope)
- [License](#license)

## About

PYDP was built as a competition demo. It brings opportunity discovery, guided learning, policy drafting and progress tracking into one responsive workspace, so a student can go from an interest in a public issue to a reviewed policy brief. The current release is an interactive frontend with browser-based persistence and clearly labelled demonstration content.

## Features

- **Opportunity discovery**: browse sample scholarships, internships, dialogues, conferences and policy research opportunities with category filters and search.
- **Guided learning**: work through five lessons with explanations, worked examples, exercises and completion tracking.
- **Policy brief workspace**: develop a brief through six steps covering the issue, evidence, options, recommendations, the complete brief and review readiness.
- **Submission workflow**: enter student details, review a draft, complete confirmations and receive a simulated submission acknowledgement.
- **Mentor and discussion records**: record guidance requests and capture insights from discussions.
- **Portfolio and feedback**: review learning progress, submission status, suggested actions, saved exercises and revision history. Explore four feedback categories without changing the saved submission.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org/) (App Router) |
| UI | React 19 and TypeScript |
| Styling | [Tailwind CSS 4](https://tailwindcss.com/) and shared CSS design tokens |
| Icons | [Lucide React](https://lucide.dev/) |
| Custom selects | [Radix UI Select](https://www.radix-ui.com/primitives/docs/components/select) |
| State and persistence | React context, `useSyncExternalStore` and browser `localStorage` |
| Code quality | ESLint, TypeScript checks and Node.js tests |
| Hosting | [Vercel](https://vercel.com/) |

## Application routes

| Route | Page | Purpose |
| --- | --- | --- |
| `/` | Home | Entry pathways, learning progress and the latest submission |
| `/opportunities` | Opportunity Map | Search, filter and inspect sample opportunities |
| `/learning` | Learning Hub | Lessons, exercises and learning progress |
| `/lab` | Policy Lab | Policy brief drafting and readiness checks |
| `/submit` | Submission | Student details, confirmations and simulated handover |
| `/mentors` | Mentor Connect | Guidance requests and discussion contributions |
| `/portfolio` | My Portfolio | Feedback, next steps, learning records and revisions |

## Interface and accessibility

The interface uses a navy, teal and ivory palette, square-corner components, consistent spacing and clear separation between sections.

| Light theme | |
| :---: | :---: |
| ![Learning Hub in the light theme](docs/screenshots/light-learning.png) | ![My Portfolio in the light theme](docs/screenshots/light-portfolio.png) |

- **Light and dark themes** follow the system preference on the first visit, and later choices are remembered.
- **Navigation**: active links use bold text and an underline. Page changes start at the top, and hash links keep their anchor targets.
- **Mobile navigation**: a full-screen drawer opens from the right, locks background scrolling, manages keyboard focus and closes with <kbd>Esc</kbd>.
- **Accessible controls**: forms have associated labels, visible focus indicators, keyboard-accessible selects and status announcements. Review categories include text labels alongside colour.
- **Reading and motion**: a skip link, custom scrollbars, readable journey steps and reduced-motion support.
- **Fonts**: headings use Georgia, and body text uses Inter where installed, otherwise the system sans-serif font. No web fonts are downloaded.

## Data and persistence

Application data is stored locally in the current browser and origin.

| Storage key | Contents |
| --- | --- |
| `pydp_demo` | Draft answers, lesson exercises, completion records, student details, submission information, revisions, guidance requests and discussion notes |
| `pydp_theme` | Selected light or dark theme |

Exercise text is saved while typing. **Save answer to My Draft** and **Mark lesson complete** copy an exercise into its matching Policy Lab section, and saving the exercise again updates that section. Policy Lab edits and readiness checks save automatically.

The state store supports cross-tab updates and recovers from malformed stored data. If browser storage is unavailable, changes stay in memory for the current session and the interface shows a notification. Data is not synchronised between devices, and clearing browser site data removes saved progress.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20.9 or later (as set in `package.json`)
- [pnpm](https://pnpm.io/)

### 1. Clone and install

```bash
git clone https://github.com/MuddasarGhafoor/PYDP.git
cd PYDP
pnpm install
```

### 2. Run the app

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). No environment variables, API credentials or database are needed.

### Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the development server with Turbopack |
| `pnpm build` | Create the production build with Turbopack |
| `pnpm start` | Serve the production build |
| `pnpm dev:webpack` | Start development with Webpack |
| `pnpm build:webpack` | Create a production build with Webpack |
| `pnpm typecheck` | Generate Next.js route types and check TypeScript |
| `pnpm lint` | Run ESLint |
| `pnpm test` | Run persistence and state-recovery tests |

### Windows build troubleshooting

If Turbopack reports a CSS-worker startup failure, use the Webpack commands instead: `pnpm dev:webpack` for development, or `pnpm build:webpack` followed by `pnpm start` for production.

## Project structure

```text
src/
├── app/
│   ├── page.tsx                  # Home page
│   ├── layout.tsx                # Shared layout, theme script and metadata
│   ├── globals.css               # Design tokens, themes and responsive styles
│   ├── icon.svg                  # Browser tab icon (with favicon.ico and apple-icon.png)
│   ├── sitemap.ts                # sitemap.xml with every page
│   ├── robots.ts                 # robots.txt
│   ├── opportunities/page.tsx
│   ├── learning/page.tsx
│   ├── lab/page.tsx
│   ├── submit/page.tsx
│   ├── mentors/page.tsx
│   └── portfolio/page.tsx
├── components/
│   ├── providers.tsx             # Application state and notifications
│   ├── route-scroll-reset.tsx    # Scroll position on route changes
│   ├── site-shell.tsx            # Navigation, mobile drawer and footer
│   └── ui.tsx                    # Shared form and presentation components
└── lib/
    ├── content.ts                # Lessons, opportunities, fields and feedback
    ├── site-url.ts               # Live address used by the sitemap and robots.txt
    └── store.ts                  # Persistence and stored-state normalisation
scripts/
└── store.test.cjs                # State and persistence tests
docs/screenshots/                 # Images used in this README
```

The `@/*` import alias maps to `src/*`. Tailwind is configured in CSS, with its PostCSS integration in `postcss.config.mjs`.

## Development checks

Before submitting a change, run:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

The persistence tests cover malformed storage, saved-data compatibility, subscriber notifications, storage failures and cross-tab updates. For interface changes, also check desktop and mobile layouts, both themes, keyboard navigation and the affected student workflow.

## Deployment

The live version runs on Vercel:

1. Import the repository into [Vercel](https://vercel.com/new).
2. Keep the detected Next.js settings. No environment variables are needed.
3. Deploy.

The sitemap (`/sitemap.xml`) and `robots.txt` use Vercel's production address automatically. If you add a custom domain, set `NEXT_PUBLIC_SITE_URL` to it (see [`.env.example`](.env.example)).

## Demo notice and current scope

PYDP is a competition demo. The complete frontend journey works with demonstration data:

- Opportunity listings and learning resources are illustrative, and official application links are not connected.
- Submissions create a local reference and show sample Yellow feedback. They are not sent to an external review panel.
- Green, Yellow, Blue and Red feedback previews are illustrative and don't overwrite the saved submission.
- Mentor guidance requests are recorded locally and are not sent to a mentor.
- Authentication, server-side storage, live opportunity feeds and external review integrations are not implemented.

Internal feedback represents learning guidance, not external acceptance, funding approval or a guaranteed referral. Use sample student details when demonstrating the platform.

## License

Released under the [MIT License](LICENSE). © 2026 Muddasar Ali Ghafoor.

---

<div align="center">

Built by [MuddasarGhafoor](https://github.com/MuddasarGhafoor) · [Live demo](https://pydp.vercel.app/)

</div>
