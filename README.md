<div align="center">

# 🦷 DentAssist AI

**An AI front desk for dental clinics.** It chats with patients, books and changes appointments, flags dental emergencies to the on-call dentist, and gives staff a live dashboard of everything it handled.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

[Live chat demo](https://dent-assist-ai.vercel.app) · [Staff dashboard demo](https://gold-dent-dashboard.vercel.app)

</div>

---

## The problem

Small clinics miss calls while the receptionist is busy, and every missed call can be a lost patient. Emergencies such as severe pain or swelling need a dentist quickly, even after hours.

## What DentAssist does

| | |
|---|---|
| 💬 **Answers patients** | A chat agent answers questions about the clinic and remembers the conversation |
| 📅 **Books appointments** | Checks Google Calendar, books, reschedules or cancels, and confirms by email and SMS |
| 🚨 **Flags emergencies** | Spots urgent symptoms and alerts the on-call dentist by SMS right away |
| 📝 **Logs everything** | Every chat, booking and emergency is stored for the clinic |
| 📊 **Shows staff a live view** | A React dashboard lists calls, chats, bookings and sentiment as they happen |

## How it works

```mermaid
flowchart LR
    P[Patient] -->|chat| W[Web chat widget<br/>Vercel]
    W --> A[Chat Agent<br/>n8n AI agent + Gemini]
    A -->|tool| M[Appointment Manager<br/>n8n]
    A -->|urgent symptoms| E[Emergency flow<br/>n8n]
    M --> C[(Google Calendar)]
    M --> DB[(Supabase Postgres)]
    M -->|confirmation| G[Gmail]
    E -->|SMS| T[Twilio to on-call dentist]
    A --> L[Logging flow]
    L --> DB
    DB --> D[Staff dashboard<br/>React + Supabase]
```

## Repository layout

```
DentAssist-AI/
├── agent-infrastructure/
│   ├── n8n-workflows/        # Chat Agent, Appointment Manager, booking, emergency, logging
│   ├── database/             # Supabase schema: patients, appointments, chat history
│   └── N8N-SETUP-GUIDE.md    # step-by-step setup
├── web-app/                  # patient chat widget + serverless API (Vercel)
└── dashboard/                # staff dashboard (React + Vite + Supabase)
```

## Quick start

**1. The agent (n8n)**

1. Create the tables by running `agent-infrastructure/database/01_supabase_crm_schema.sql` in your Supabase SQL editor.
2. In n8n, import each file from `agent-infrastructure/n8n-workflows/`.
3. Connect the credentials each workflow asks for: Google Calendar, Gmail, Google Sheets, Postgres (Supabase), Twilio and Gemini.
4. Follow [the setup guide](agent-infrastructure/N8N-SETUP-GUIDE.md) for the details.

**2. The chat widget**

```bash
cd web-app
cp .env.example .env   # add your Gemini key and n8n webhook URLs
npm install
npx vercel dev
```

**3. The staff dashboard**

```bash
cd dashboard
npm install
npm run dev
```

Set your Supabase project URL, anon key and clinic details at the top of `dashboard/src/App.jsx`. Turn on Row Level Security for every table the dashboard reads.

## Tech stack

| Layer | Tools |
|---|---|
| Agent and workflows | n8n AI Agent, Google Gemini, Postgres chat memory |
| Data | Supabase (Postgres), Google Sheets |
| Scheduling and messages | Google Calendar, Gmail, Twilio SMS |
| Front end | Vanilla JS chat widget, React 19 + Vite dashboard |
| Hosting | Vercel, n8n Cloud |

## Author

Built by **Wajid Javed**, AI Automation Engineer in Lahore. [LinkedIn](https://www.linkedin.com/in/wajid-javed160/) · [GitHub](https://github.com/Wajid16)

The staff dashboard was first built as a separate repo, Gold-Dent-Dashboard, and now lives here in `dashboard/`.

## License

MIT, see [LICENSE](LICENSE).
