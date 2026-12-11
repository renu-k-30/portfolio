# Renuka Kamaraj — Developer Portfolio

A responsive portfolio presenting Renuka's frontend and full stack development experience, selected projects, technical architecture visualizations, and contact details.

## Technologies

- React 18, TypeScript, and Vite
- Tailwind CSS 4
- Framer Motion
- Lucide icons
- Formspree contact form

## Features

- Responsive dark violet portfolio layout with animated sections
- Project case studies with custom architecture and workflow visualizations
- Skills, experience, and capabilities sections
- Contact form with validation, submission feedback, and a honeypot field
- Downloadable PDF resume

## Local development

Requirements: Node.js 20 or newer and npm.

```bash
npm install
Copy-Item .env.example .env   # PowerShell; use `cp .env.example .env` on macOS/Linux
npm run dev
```

Vite prints the local development URL in the terminal. Configure `VITE_FORMSPREE_ENDPOINT` in `.env` for contact form submissions; the supplied endpoint is in `.env.example`.

## Checks and production build

```bash
npm run lint
npm run build
npm run preview
```

The production output is written to `dist/`.

## Deployment

The project is configured for Vercel's Vite deployment defaults: build command `npm run build`, output directory `dist`, and install command `npm install`. Add `VITE_FORMSPREE_ENDPOINT` to the Vercel project's environment variables and redeploy after changes. See [SETUP_GUIDE.md](SETUP_GUIDE.md) for Formspree notification setup and resume details.

## Repository

The source is intended for a public GitHub repository named `portfolio`.
