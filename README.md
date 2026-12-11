# Dusk

A personal task manager that answers three questions: **what to do**, **where each task stopped** and **what the next step is**.

Dusk replaces the notepad for tracking daily work and pending items. Creating a task is still as fast as writing a line, but each task gets a status, who you are waiting on, a next action, a review date and a history that builds itself.

**Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Zustand · Supabase · Zod · Vitest**

**Live app:** [dusk-sand.vercel.app](https://dusk-sand.vercel.app) (personal tool, sign-in required)

![Dusk sign-in screen](docs/assets/sign-in.webp)

> The interface is in Brazilian Portuguese, with the **Pastel Dusk** dark theme, for desktop and mobile. Data lives in Supabase, with a local queue so the app keeps working offline.

## Main features

- **Daily dashboard:** the situation in one sentence, what to do today, an urgency map, a two-week calendar and weekly, biweekly and monthly reports.
- **Quick capture:** press `N`, type a title and hit Enter.
- **Structured progress:** status, what was done, who you are waiting on, next action and review date, with automatic history.
- **List and Kanban views** (drag and drop with dnd-kit), search, filters and smart sorting.
- **Projects, subtasks, today's focus and archive.**
- **Sync across devices**, push notifications and JSON backup.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI, lucide-react, dnd-kit |
| State and validation | Zustand, Zod, date-fns |
| Data | Supabase (Postgres + auth), offline queue |
| Quality | ESLint, TypeScript strict checks, Vitest |
| Deploy | Vercel, Web Push |

## Getting started

```bash
npm install
```

```bash
cp .env.example .env.local
```

Fill `.env.local` with your Supabase URL and publishable key.

```bash
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript |
| `npm test` | Tests (Vitest) |

## Documentation

The project docs are in Portuguese. Start with [`AGENTS.md`](AGENTS.md), which maps where each piece of information lives and the rules for keeping the docs current.

- [`docs/FEATURES.md`](docs/FEATURES.md): what the app does today
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): how it works inside
- [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md): data and database
- [`docs/DASHBOARD.md`](docs/DASHBOARD.md): dashboard, metrics and ideas
- [`docs/SETUP.md`](docs/SETUP.md): configuration, Supabase and Vercel
- [`docs/TECHNICAL_DECISIONS.md`](docs/TECHNICAL_DECISIONS.md): technical decisions
- [`CHANGELOG.md`](CHANGELOG.md): what changed and when

## Author

Built by **Marco Galvão**. [Portfolio](https://www.marcogalvao.com.br/en) · [LinkedIn](https://www.linkedin.com/in/marcoagalvao/)
