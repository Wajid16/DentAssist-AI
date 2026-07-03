# DentAssist AI

AI booking and support agent for dental clinics — handles patient calls and chat, books appointments, flags emergencies, and logs every interaction, without a human answering the phone.

## How it's built

**`agent-infrastructure/`** — n8n workflows that do the actual work:
- `DentAssist - Chat Agent [Production v2].json` — the conversational agent patients talk to
- `DentAssist - Appointment Manager [Production v2].json` — booking logic and calendar sync
- `booking-workflow.json` / `emergency-workflow.json` / `logging-workflow.json` — supporting flows for scheduling, urgent-symptom triage, and interaction logging
- `database/01_supabase_crm_schema.sql` — the Supabase schema backing bookings, interactions, and emergency logs

**`web-app/`** — a small Vercel-deployed front end (`api/chat.js`, `api/history.js`) that talks to Google's Gemini and OpenAI APIs and renders the chat widget in `public/`.

## Setup

See `agent-infrastructure/N8N-SETUP-GUIDE.md` for the full walkthrough: Google Sheets/Calendar credentials, Twilio, and importing the workflows into n8n.

## Stack

n8n · Supabase (Postgres) · Google Gemini · OpenAI · Vercel
