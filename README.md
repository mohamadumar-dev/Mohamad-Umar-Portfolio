# Mohamad Umar — Full-Stack Developer Portfolio

A personal portfolio built with Next.js, React, TypeScript, and Supabase. The project includes public portfolio pages and an admin area for managing portfolio content and contact messages.

## Technology

- Next.js App Router
- React and TypeScript
- Supabase (SSR and JavaScript client)
- Framer Motion
- Tailwind CSS
- ESLint

## Project areas

- Home, About, Projects, Services, Skills, Education, and Contact pages
- Hire/contact workflow
- Admin dashboard for project and message management
- Supabase client, server, and middleware utilities

## Getting started

Requirements: Node.js and npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Environment configuration

Create a local `.env.local` file and configure the Supabase values required by the application. Use the variable names referenced by the source code and never commit real credentials.

## Quality checks

```bash
npm run lint
npm run build
```

## Security

- Keep Supabase keys and authentication secrets in private environment variables.
- Do not commit `.env.local` or production credentials.
- Review admin access controls before deployment.
