# Clinic Dashboard

Operations dashboard for a dental clinic running an AI phone/chat agent (see [DentAssist-AI](https://github.com/wajid16/DentAssist-AI)) — gives staff a live view of every call and booking the agent handles.

## What it shows

- Live call and chat interactions, with per-call sentiment (positive / neutral / negative)
- Booking actions as they happen: booked, cancelled, rescheduled, availability checks, lookups
- Call duration, timestamps, and caller identification status
- Supabase-authenticated staff login (login / signup / password reset)

## Stack

React 19 · Vite · Supabase (auth + realtime data)

## Setup

The Supabase URL, anon key, and clinic identifiers are set at the top of `src/App.jsx` — swap those four constants to point the dashboard at a different clinic's project.

> Note: the anon key is safe to expose client-side by design, but only if Row Level Security is enabled on every table it reads from — worth double-checking before deploying for a new clinic.

```bash
npm install
npm run dev
```
