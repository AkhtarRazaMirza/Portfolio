# Akhtar Raza — Full-Stack Developer Portfolio

Hey! I'm **Akhtar Raza**, a Full-Stack Developer and BCA student from Uttar Pradesh, India.

This repository contains the source code for my personal portfolio. It showcases my projects, technical skills, engineering experience, and selected achievements.

**Portfolio:** [akhtarraza.in](https://www.akhtarraza.in/)

---

## What's Inside

- **Interactive introduction** — Hero section with animated role descriptions, profile links, and resume access.
- **GitHub activity** — Contribution calendar and activity statistics powered by GitHub's GraphQL API through a Next.js API route.
- **Project showcase** — Selected full-stack projects with descriptions, technologies, features, source code, and live demos.
- **Technical skills** — Organized overview of frontend, backend, database, and development tools.
- **Contact form** — Server-side validated contact form with email delivery through Resend.
- **Responsive interface** — Mobile-friendly layouts, Framer Motion animations, and accessible Radix UI components.

## Featured Projects

### 1. Form Engine
A full-stack SaaS form builder and survey workspace with a visual drag-and-drop editor, secure authentication, and response management.

- **Technologies:** Next.js, TypeScript, tRPC, Express, PostgreSQL, Drizzle ORM, Turborepo.
- **Highlights:** Form builder, field reordering, HTTP-only cookie authentication, CSV exports.
- [GitHub Repository](https://github.com/AkhtarRazaMirza/Form-Engine)

### 2. Stelix
An AI-assisted productivity workspace that brings Gmail and Google Calendar workflows into one interface.

- **Technologies:** Next.js, TypeScript, Express, PostgreSQL, Drizzle ORM, Groq.
- **Highlights:** Email workflows, calendar management, AI productivity assistant, unified dashboard.
- [Live Demo](https://stelix.akhtarraza.in/) · [GitHub Repository](https://github.com/AkhtarRazaMirza/stelix)

### 3. AI PPT Generator
An AI-powered platform for creating and exporting presentation decks from prompts.

- **Technologies:** React, TanStack Start, TypeScript, PostgreSQL, Inngest, OpenRouter.
- **Highlights:** Prompt-to-deck generation, customizable presentations, background generation workflows.
- [Live Demo](https://ppt.akhtarraza.in/) · [GitHub Repository](https://github.com/AkhtarRazaMirza/Ai-Ppt-genrator)

### 4. Chaibook — AI Learning & Research
An AI-assisted research workspace for exploring documents, websites, and videos using retrieval-augmented generation.

- **Technologies:** Next.js, React, Express, PostgreSQL, Prisma, OpenRouter, Pinecone.
- **Highlights:** Multi-source ingestion, semantic retrieval, cited answers, summaries, flashcards, and quizzes.
- [Live Demo](https://lm.akhtarraza.in/) · [GitHub Repository](https://github.com/AkhtarRazaMirza/NoteBook-ML)

### 5. PollBoard
A real-time polling and analytics platform. Awarded **1st place and a ₹5,000 prize at the CodeEra Hackathon**.

- **Technologies:** React, Node.js, Express, MongoDB, Socket.IO, Tailwind CSS.
- **Highlights:** Live poll updates, anonymous and authenticated voting, analytics, CSV export.
- [Live Demo](https://pollboard-opal.vercel.app/) · [GitHub Repository](https://github.com/AkhtarRazaMirza/PollBoard)

### 6. Travel Agency Platform
A commercial travel platform built for a travel agency, with package management and booking inquiry workflows.

- **Technologies:** Next.js, TypeScript, Tailwind CSS, PostgreSQL, Drizzle ORM, Redis.
- **Highlights:** Travel package catalog, administrative CMS, blog management, WhatsApp inquiry workflow.
- [Live Website](https://aimstravels.in/)

---

## Technology Stack

**Frontend**
- React, Next.js, TypeScript, JavaScript
- Tailwind CSS 3, Radix UI, Framer Motion
- React Hook Form, Zod

**Backend**
- Node.js, Express.js
- REST APIs, tRPC
- JWT authentication

**Databases and ORM**
- PostgreSQL, MongoDB, Redis
- Prisma, Drizzle ORM

**Tools and Integrations**
- Git, GitHub, Docker, Vercel
- Octokit, Resend
- OpenAI API and AI integrations

---

## Project Structure

\`\`\`text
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
│   └── index.ts
├── public/
├── tailwind.config.ts
└── package.json
\`\`\`

## Run Locally

### Prerequisites
- Node.js and npm
- GitHub personal access token for contribution data
- Resend API key for contact form email delivery

### 1. Clone the repository

\`\`\`bash
git clone https://github.com/AkhtarRazaMirza/Portfolio.git
cd Portfolio
\`\`\`

### 2. Install dependencies

\`\`\`bash
npm install
\`\`\`

### 3. Configure environment variables

Create a `.env.local` file in the project root:

\`\`\`env
# GitHub API access
GITHUB_TOKEN=your_github_token

# Resend email service
RESEND_API_KEY=your_resend_api_key

# Optional contact recipient override
CONTACT_EMAIL=your_email@example.com

# Optional sender override
RESEND_FROM_EMAIL=Your Name <verified-sender@yourdomain.com>
\`\`\`

The sender address must be verified with Resend. Keep all secret keys server-side and never commit `.env.local`.

Without `GITHUB_TOKEN`, the GitHub activity endpoint cannot retrieve contribution data. Without `RESEND_API_KEY`, the contact form cannot send messages.

### 4. Start the development server

\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000).

## Production Build

Build and run the production application:

\`\`\`bash
npm run build
npm run start
\`\`\`

## Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run the configured Next.js lint command |

## Contact

I'm open to discussing full-stack development opportunities, internships, freelance projects, and technical collaborations.

- **Portfolio:** [akhtarraza.in](https://www.akhtarraza.in/)
- **GitHub:** [AkhtarRazaMirza](https://github.com/AkhtarRazaMirza)
- **LinkedIn:** [akhtarraza-dev](https://www.linkedin.com/in/akhtarraza-dev)

---

*Built with Next.js, React, TypeScript, and a focus on practical full-stack engineering.*

