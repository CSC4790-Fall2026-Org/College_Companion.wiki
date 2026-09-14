Frontend
-[Next.js](http://next.js/) frontend (react, typescript, approuter)

-Tailwind.css for styling

-Shadcn/ui — component library (buttons, cards, dialogs, tables, sidebar, etc.)

-PWA support (via next-pwa) — installable on phones, works offline, Android push notifications

-Hosting: Vercel (free tier)

Backend
-FastAPI (Python) — API layer, handles AI orchestration

-Hosting: Render (free tier)

Database
-Supabase — Postgres database, auth, file storage, and pgvector for AI embeddings, all in one free project

AI Chatbot
-Groq — the LLM powering the chatbot

-RAG pipeline using pgvector in Supabase — grounds chatbot answers in your curated school/deadline data instead of relying on the model's general knowledge

Deadlines/Notifs
-GitHub Actions (scheduled/cron) — checks for upcoming deadlines instead of a paid background-job service

-Resend or SendGrid (free tier) — email reminders, your reliable cross-platform channel
-Firebase Cloud Messaging — push notifications (Android PWA support; iOS support is limited)

Design
-Figma (with DHI plugin for easy conversion to [next.js](http://next.js/) code)