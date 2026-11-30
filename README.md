# Akhtar Raza — Full-Stack Developer Portfolio

Hey! I'm **Akhtar Raza**, a Full-Stack Developer and BCA student from Uttar Pradesh, India.

This repository contains the source code for my personal portfolio. It presents selected projects, technical skills, engineering work, and contact information.

**Live portfolio:** https://www.akhtarraza.in/

## What the portfolio includes

- **Interactive introduction** — animated role descriptions, profile links, and resume access.
- **Project showcase** — selected projects with descriptions, technologies, source repositories, and available live demos.
- **GitHub activity** — contribution calendar and activity statistics loaded through a Next.js API route using GitHub's GraphQL API.
- **Technical skills** — frontend, backend, database, and development tools.
- **Contact form** — server-side validation and email delivery through Resend.
- **Responsive interface** — mobile-friendly layouts, Framer Motion animations, and Radix UI components.

## Featured projects

### Form Engine
A full-stack form builder with a visual editor, publishing workflows, response management, and analytics.

- **Stack:** Next.js, TypeScript, tRPC, Express, PostgreSQL, Drizzle ORM, Turborepo.
- **Highlights:** type-safe API, resource-level authorization, HTTP-only cookie sessions, server-side submission validation, and protected CSV exports.
- **Repository:** https://github.com/AkhtarRazaMirza/Form-Engine

### Stelix
An AI-assisted productivity workspace connecting Gmail, Google Calendar, and productivity workflows.

- **Stack:** Next.js, TypeScript, Express, PostgreSQL, Drizzle ORM, Groq.
- **Highlights:** email workflows, calendar management, OAuth integrations, and AI-assisted summaries.
- **Live demo:** https://stelix.akhtarraza.in/
- **Repository:** https://github.com/AkhtarRazaMirza/stelix

### AI PPT Generator
An AI-powered application for generating and editing presentation decks from prompts.

- **Stack:** React, TanStack Start, TypeScript, PostgreSQL, Inngest, OpenRouter.
- **Highlights:** prompt-to-deck generation, editable presentations, and background generation workflows.
- **Live demo:** https://ppt.akhtarraza.in/
- **Repository:** https://github.com/AkhtarRazaMirza/Ai-Ppt-genrator

### Chaibook — AI Research & Learning
An AI-assisted research workspace for working with documents, websites, and videos using retrieval-augmented generation.

- **Stack:** Next.js, React, Express, PostgreSQL, Prisma, OpenRouter, Pinecone.
- **Highlights:** multi-source ingestion, semantic retrieval, source-cited answers, summaries, flashcards, and quizzes.
- **Live demo:** https://lm.akhtarraza.in/
- **Repository:** https://github.com/AkhtarRazaMirza/NoteBook-ML

### PollBoard
A real-time polling and analytics platform. The project received first place and a ₹5,000 prize at the CodeEra Hackathon.

- **Stack:** React, Node.js, Express, MongoDB, Socket.IO, Tailwind CSS.
- **Highlights:** live poll updates, anonymous and authenticated voting, analytics, and CSV export.
- **Live demo:** https://pollboard-opal.vercel.app/
- **Repository:** https://github.com/AkhtarRazaMirza/PollBoard

### Travel Agency Platform
A commercial travel platform built for a travel agency, with package management and booking inquiry workflows.

- **Stack:** Next.js, TypeScript, Tailwind CSS, PostgreSQL, Drizzle ORM, Redis.
- **Highlights:** travel package catalog, administrative content management, blog management, and WhatsApp inquiry workflow.
- **Live website:** https://aimstravels.in/

## Technology

| Area | Technologies |
|---|---|
| Frontend | React, Next.js, TypeScript, JavaScript |
| Styling and UI | Tailwind CSS, Radix UI, Framer Motion |
| Backend | Node.js, Express.js, REST APIs, tRPC |
| Validation | Zod, React Hook Form |
| Databases and ORM | PostgreSQL, MongoDB, Redis, Prisma, Drizzle ORM |
| Integrations | Octokit, Resend, AI APIs |
| Tools | Git, GitHub, Docker, Vercel, pnpm, Turborepo |

## Repository structure

```text
.
├── app/
│   ├── api/
│   │   ├── contact/
│   │   │   └── route.ts
│   │   └── github/
│   │       └── route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── layout/
│   ├── sections/
│   ├── ui/
│   ├── contact-form.tsx
│   └── github-stats.tsx
├── constants/
├── public/
├── tailwind.config.ts
├── next.config.ts
└── package.json
```

## Run locally

### Prerequisites

- Node.js (compatible with Next.js 15)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/AkhtarRazaMirza/Portfolio.git
cd Portfolio
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root. The following variables are read by the application:

| Variable | Required | Purpose |
|---|---|---|
| `GITHUB_TOKEN` | For GitHub contribution statistics | GitHub token used by the server-side Octokit GraphQL request |
| `RESEND_API_KEY` | For contact form email delivery | Resend API key |
| `CONTACT_EMAIL` | No | Recipient address for contact form messages; defaults to the portfolio owner's contact address in the route |
| `RESEND_FROM_EMAIL` | No | Verified sender identity; the route has a default sender value |

Keep API keys in server-side environment variables. Do not expose them through variables prefixed with `NEXT_PUBLIC_` or commit them to Git.

The GitHub activity endpoint requires a valid GitHub token with permission to read the requested public contribution data. The contact form requires a correctly configured Resend account and sender domain.

### 4. Start the development server

```bash
npm run dev
```

Open http://localhost:3000.

### 5. Create a production build

```bash
npm run build
npm start
```

## Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Next.js in development mode with Turbopack |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run lint` | Run the configured Next.js lint script |

## API routes

### Contact form — `POST /api/contact`

The contact route validates the request body on the server, enforces a 50 KB payload limit, checks a honeypot field, validates name/email/message lengths, and sends the message through Resend.

### GitHub activity — `GET /api/github?username=<username>`

The GitHub route uses the server-side `GITHUB_TOKEN` to request contribution calendar data through the GitHub GraphQL API. It returns the total contribution count and daily contribution values.

## Notes

- Third-party features depend on valid credentials and provider configuration.
- Live demos and external integrations should be checked independently; their links in this README do not guarantee continuous availability.
- This repository does not currently include an `.env.example` file. Configure the variables listed above in your local `.env.local` file.
- No open-source license is specified in this repository.

## Connect

- **Portfolio:** https://www.akhtarraza.in/
- **GitHub:** https://github.com/AkhtarRazaMirza
- **LinkedIn:** https://www.linkedin.com/in/akhtarraza-dev/

---

Built by **Akhtar Raza**.
