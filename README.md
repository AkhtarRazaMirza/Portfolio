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
│   └── index.ts
├── public/
├── tailwind.config.ts
└── package.json
```

## Run Locally

### Prerequisites

- Node.js and