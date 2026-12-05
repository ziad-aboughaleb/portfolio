# ziad.dev

[![Next.js](https://img.shields.io/badge/Next.js-16.2.3-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.4-61dafb?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](./LICENSE)

A modern, responsive developer portfolio built with **Next.js 16**, **React 19**, and **Tailwind CSS v4**. Features dark mode, animated project cards, a contact form powered by EmailJS, and automated project data synchronization from GitHub.

---

## Overview

**ziad.dev** is a personal portfolio website designed to showcase projects, skills, and provide a contact channel. It demonstrates modern frontend architecture with:

- **Next.js 16 App Router** with React Server Components and React Compiler enabled
- **Tailwind CSS v4** with custom design tokens and dark mode via CSS variables
- **TypeScript** throughout with strict type safety
- **TanStack Form** + **EmailJS** for zero-backend contact forms
- **@iconify/react** for 200k+ icons (Lucide, MDI, Devicon, Simple Icons)
- **Automated GitHub sync** — project data and screenshots refresh daily via GitHub Actions
- **Vercel-ready** deployment with zero config

---

## Key Features

| Feature               | Implementation                                                                            |
| --------------------- | ----------------------------------------------------------------------------------------- |
| **Hero & About**      | Animated hero with tech stack cards, detailed skills breakdown (Frontend, Backend, Tools) |
| **Projects Showcase** | Responsive grid with hover animations, live demo & GitHub links, topic tags               |
| **Contact Form**      | Client-side validation via TanStack Form, EmailJS delivery, toast notifications (Sonner)  |
| **Dark Mode**         | Persisted in `localStorage`, respects system preference, smooth transitions               |
| **Responsive Nav**    | Mobile hamburger menu, scroll-aware header with backdrop blur                             |
| **Project Sync**      | Daily GitHub Action fetches repo metadata & Microlink screenshots                         |
| **Performance**       | Next.js Image optimization, font optimization, React Compiler for memoization             |

---

## Prerequisites

- **Node.js** ≥ 20 (LTS recommended)
- **npm** ≥ 10 (or pnpm/yarn)
- **EmailJS account** for contact form (free tier available)

---

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/ziad-aboughaleb/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env.local
# Edit .env.local with your EmailJS credentials

# 4. Run development server
npm run dev
# Open http://localhost:3000
```

### Environment Variables

Create `.env.local` at the project root with your EmailJS credentials (get them at [emailjs.com](https://www.emailjs.com/)):

| Variable                          | Required | Description         |
| --------------------------------- | -------- | ------------------- |
| `NEXT_PUBLIC_EMAILJS_SERVICE_ID`  | Yes      | EmailJS service ID  |
| `NEXT_PUBLIC_EMAILJS_TEMPLATE_ID` | Yes      | EmailJS template ID |
| `NEXT_PUBLIC_EMAILJS_PUBLIC_KEY`  | Yes      | EmailJS public key  |

> **Note:** All client-exposed variables must be prefixed with `NEXT_PUBLIC_`. Never commit `.env.local`.

---

## Project Structure

```
portfolio/
├── .github/
│   └── workflows/
│       ├── sync.yml           # Daily project data sync (GitHub Action)
│       └── sync-assets.mjs    # Sync script: fetches repo data + Microlink screenshots
├── public/
│   ├── homeImg.avif           # Hero image
│   └── projects/              # Auto-synced project screenshots
├── src/
│   ├── app/
│   │   ├── globals.css        # Tailwind v4 theme, CSS variables, base styles
│   │   ├── layout.tsx         # Root layout: header, toaster, metadata
│   │   └── page.tsx           # Home page: composes all sections
│   ├── components/
│   │   ├── sections/          # Page-level sections
│   │   │   ├── Header.tsx     # Fixed nav, dark mode toggle, mobile menu
│   │   │   ├── Home.tsx       # Hero, CTA buttons, tech stack cards
│   │   │   ├── About.tsx      # Bio + skills grid (Frontend/Backend/Tools)
│   │   │   ├── Projects.tsx   # Project grid fed from projectData.json
│   │   │   ├── Contact.tsx    # Contact info + Form component
│   │   │   └── Footer.tsx     # Copyright + social links
│   │   └── ui/                # Reusable UI primitives
│   │       ├── DarkModeBtn.tsx # Theme toggle with localStorage persistence
│   │       ├── Form.tsx       # TanStack Form + EmailJS contact form
│   │       ├── Nav.tsx        # Responsive navigation (desktop + mobile)
│   │       ├── ProjectCard.tsx # Project display card with hover effects
│   │       └── StackIcon.tsx  # Icon + label for tech stack badges
│   ├── data/
│   │   └── projectData.json   # Auto-generated project metadata (source of truth)
│   └── utils/
│       ├── cn.ts              # clsx + tailwind-merge helper
│       └── useScroll.ts       # Scroll position hook (25px threshold)
├── .env.example               # Environment variable template
├── next.config.ts             # Next.js config (React Compiler enabled)
├── package.json               # Dependencies & scripts
├── postcss.config.mjs         # Tailwind v4 PostCSS plugin
└── tsconfig.json              # TypeScript config (strict mode)
```

---

## Development

### Available Scripts

| Command         | Description                             |
| --------------- | --------------------------------------- |
| `npm run dev`   | Start development server with Turbopack |
| `npm run build` | Production build (static export ready)  |
| `npm run start` | Run production server locally           |
| `npm run lint`  | Run ESLint (Next.js config)             |

### Type Checking

```bash
npx tsc --noEmit
```

### Adding a New Project

Projects are **automatically synced** from the `PROJECTS` array in `.github/workflows/sync-assets.mjs`. To add a project:

1. Edit `.github/workflows/sync-assets.mjs` and add an entry to the `PROJECTS` array:
   ```js
   {
     name: "My Project",
     owner: "github-username",
     repo: "repo-name",
     description: "Short description for the card",
     topics: ["tag1", "tag2"],
   }
   ```
2. Push to `main` — the daily workflow (or manual `workflow_dispatch`) will:
   - Fetch repository metadata via GitHub API
   - Generate a screenshot via Microlink
   - Update `src/data/projectData.json` and `public/projects/`
   - Commit changes back to the repo

> **Manual trigger:** Go to Actions → "Sync Project Assets" → Run workflow.

---

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import project in Vercel
3. Add environment variables in Vercel dashboard (same as `.env.local`)
4. Deploy — zero config required

### Docker

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
EXPOSE 3000
CMD ["node", "server.js"]
```

Add `output: "standalone"` to `next.config.ts` for standalone output.

### Static Export

For fully static hosting (Netlify, Cloudflare Pages, GitHub Pages):

```ts
// next.config.ts
const nextConfig: NextConfig = {
  reactCompiler: true,
  output: "export",
  images: { unoptimized: true },
};
export default nextConfig;
```

Then run `npm run build` and deploy the `out/` directory.

---

## Architecture Highlights

### React Compiler

Enabled in `next.config.ts` — automatic memoization eliminates `useMemo`, `useCallback`, and `React.memo` boilerplate.

### Tailwind CSS v4 Theme System

Custom design tokens in `globals.css` using `@theme`:

- Semantic color aliases (`--color-accent`, `--color-dark`, `--color-light`)
- Consistent spacing, typography, and border radius scales
- Dark mode via `.dark` class on `<body>` (CSS variables swap automatically)

### Component Patterns

- **Server Components by default** — only `"use client"` where interactivity is needed (Header, Form, DarkModeBtn, Nav)
- **Colocation** — sections compose UI primitives; data lives in `src/data/`
- **Type-safe props** — all components use explicit TypeScript interfaces

### Contact Form Flow

```
User submits → TanStack Form validates → EmailJS.send() → Sonner toast → Form reset
```

No backend required; EmailJS handles delivery to your inbox.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make changes with type-safe, linted code
4. Run `npm run lint` and `npx tsc --noEmit`
5. Commit with conventional messages: `feat: add project filter`
6. Open a Pull Request

For larger changes, open an issue first to discuss scope.

---

## License

MIT License — see [LICENSE](./LICENSE) for details.

---

## Links

- **Live Site:** [ziad.dev](https://ziad-aboughaleb.vercel.app) (or your deployment URL)
- **GitHub:** [@ziad-aboughaleb](https://github.com/ziad-aboughaleb)
- **LinkedIn:** [in/ziad-aboughaleb](https://www.linkedin.com/in/ziad-aboughaleb)
- **Email:** ziadaboughaleb@gmail.com
