# Portfolio Setup Guide

## Contact form

The Contact section posts Name, Email, Subject, and Message to the Formspree endpoint configured in `VITE_FORMSPREE_ENDPOINT`. The repository's `.env.example` contains the provided endpoint. For local development, copy it to `.env` and restart Vite:

```bash
Copy-Item .env.example .env
npm run dev
```

For Vercel, add `VITE_FORMSPREE_ENDPOINT` with the same endpoint under **Project Settings → Environment Variables**, for Production and Preview as needed, then redeploy. This form ID is public by design; do not put private keys in any `VITE_*` variable.

Formspree sends notifications to the address configured for the form in its dashboard. Sign in to Formspree, open the form for `mjyrywdv`, and confirm the notification recipient and email verification status. Account-created forms may require email verification before notifications can be delivered. If the form has not yet been created under your account, create or claim it there and confirm its endpoint matches the provided URL.

The form validates required fields and email format, shows submission status, prevents repeat clicks while sending, and includes Formspree's `_gotcha` honeypot field. A real end-to-end test requires the deployed or local site to submit a message and confirmation that it arrives at the configured recipient.

## Resume

The resume is served from `public/Renuka_Kamaraj_Resume_new.pdf`, with download links configured in `src/config/personalDetails.ts`. Keep the asset in `public/` so Vite copies it to the production output.

## Commands

```bash
npm install
npm run dev
npm run lint
npm run build
npm run preview
```
