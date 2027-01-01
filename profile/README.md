# NordicApply

**AI-powered job application workspace built for the Norwegian job market.**

NordicApply combines structured CV management, Norwegian job discovery, profile-to-job match analysis, tailored cover letter and CV generation, encrypted document storage, deadline calendar sync, and real-time voice/avatar interview coaching in a single bilingual (`nb` / `en`) platform.

---

## What We Build

- **Structured Profile & Multimodal CV Import** — Parse PDFs, DOCX, TXT, and images into a structured candidate profile with automatic timeline sorting and reference privacy.
- **Norwegian Job Discovery & Match Analysis** — Background-ingested job catalog, live previews, side-by-side comparison, and AI profile-to-job match scoring.
- **Tailored Cover Letters & CVs** — Per-job workspace with targeted cover letter revision, version history, and bilingual (`nb`/`en`) tailored CV export (PDF / DOCX).
- **Encrypted Document Vault & Calendar Sync** — AES-256-GCM encrypted career document storage and private `.ics` / `webcal://` deadline & interview calendar feeds.
- **Virtual Interview Coach** — Real-time voice and optional live avatar interview practice powered by Google Gemini Live and Vertex AI.

---

## Tech Stack

- **Frontend:** React 18, Vite 6, Tailwind CSS 3, TanStack Query v5
- **Backend:** Node.js 24, Express 5, WebSockets, Server-Sent Events
- **Data & Infrastructure:** PostgreSQL, Prisma 7, Redis, Cloudflare R2, Sentry
- **AI:** Google Gemini Interactions API, Gemini Live, Vertex AI

---

## Repositories

- **[NordicApply](https://github.com/NordicApply/NordicApply)** — Core full-stack web application, API, background workers, and test suite.
- **[NordicApply-Mobile](https://github.com/NordicApply/NordicApply-Mobile)** — Mobile application client for NordicApply.
