<div align="center">

# NEDHIVE AI

### The AI-Native Meeting Operating System

**Every meeting. Every person. A different perspective.**

[![Website](https://img.shields.io/badge/Website-nedhive.ai-6366f1?style=for-the-badge&logoColor=white)](https://nedhive.ai)
[![Status](https://img.shields.io/badge/Status-In%20Development-10b981?style=for-the-badge)](https://github.com/NedHive)
[![License](https://img.shields.io/badge/License-Proprietary-ef4444?style=for-the-badge)](https://github.com/NedHive)

</div>

---

## What is NEDHIVE AI?

NEDHIVE AI transforms every meeting into a structured, searchable, and actionable knowledge asset — personalized for every person in the room.

Most meeting tools give everyone the same generic summary. NEDHIVE is different. Our core engine generates a **perspective-based Minutes of Meeting (MOM)** for each participant, filtered through the lens of their role, seniority, industry, and function. The CTO sees strategy and resource implications. The engineer sees tasks and technical decisions. The designer sees UX feedback and design assignments. All from the same meeting.

> *One meeting. Personalized intelligence for everyone who was there.*

---

## Core Capabilities

<table>
<tr>
<td width="50%">

### 🎯 Perspective-Based MOMs
Each participant receives a personalized minutes of meeting — not a one-size-fits-all summary. Filtered by role, job function, seniority, and industry context.

</td>
<td width="50%">

### 🎙️ Live Meeting Rooms
Real-time video and audio powered by a mediasoup SFU. In-meeting chat, hand-raise, live captions, and participant management built in.

</td>
</tr>
<tr>
<td width="50%">

### 🌐 Live Translation
Captions and MOMs delivered in each participant's preferred language. Built for multilingual teams from day one.

</td>
<td width="50%">

### 🤖 AI Pre-Meeting Brief
60 minutes before every meeting, each participant receives a personalized AI-generated brief — open action items, key context, and talking points.

</td>
</tr>
<tr>
<td width="50%">

### 📊 Meeting Health Score
Every meeting gets a 0–100 quality score across five dimensions: decisions made, ownership clarity, participation balance, time efficiency, and agenda adherence.

</td>
<td width="50%">

### 🔍 Knowledge Base + Search
Every transcript, decision, and action item is embedded and indexed. Search semantically across your entire meeting history with pgvector-powered RAG.

</td>
</tr>
<tr>
<td width="50%">

### 🔄 Recurring Meeting Intelligence
Cross-series pattern analysis. Detect recurring blockers, ownership gaps, and agenda drift before they become problems.

</td>
<td width="50%">

### 📁 Async Meetings
Upload a recording or audio file and get the full AI intelligence pipeline — transcript, speaker attribution, perspective MOMs, action items — without a live meeting.

</td>
</tr>
</table>

---

## Who It's For

| User | How NEDHIVE helps |
|------|------------------|
| **Individual professionals** | Personal AI notetaker — works for any meeting you join, anywhere |
| **Engineering teams** | Sprint planning, architecture decisions, and tasks auto-extracted per engineer |
| **Product managers** | Feature decisions, timelines, and stakeholder asks surfaced in every MOM |
| **Executives** | Strategic summaries, risk flags, and resource implications — no noise |
| **Organizations** | GitHub-style teams and orgs, shared knowledge base, calendar integration |

---

## Plans

| Plan | Price | Highlights |
|------|-------|-----------|
| **Free** | $0 / month | 3 meetings/month · 45-min limit · live room access |
| **Personal Pro** | $19 / month | Unlimited meetings · AI MOMs · knowledge base · 90-day storage |
| **Team** | $15 / user / month | Org + teams · shared knowledge base · Jira + Slack · 1-year storage |
| **Enterprise** | Custom | SSO/SAML · RBAC · audit logs · custom AI agents · private RAG · 99.99% SLA |

---

## Technology

NEDHIVE is built as a secure, encrypted, multi-service platform:

```
Next.js 15        →  Web frontend (App Router · Ant Design · TanStack Query)
NestJS + Fastify  →  REST API + BullMQ job queues
FastAPI           →  AI service (Whisper · pyannote · GPT-4o)
mediasoup SFU     →  Real-time WebRTC audio/video
PostgreSQL 16     →  Primary database with pgvector for embeddings
Redis             →  Caching · queues · real-time room state
```

**Security:** AES-256-GCM encrypted inter-service communication · RS256 JWTs · end-to-end participant privacy

---

## Roadmap

```
✅  Foundation          Monorepo scaffold · Docker · AES encryption
✅  Auth + Onboarding   Email/Google OAuth · RS256 JWT · user profiles
🔨  Organizations       GitHub-style orgs · teams · member management
⬜  Meetings + Calendar  Scheduling · recurring meetings · booking links
⬜  Live Meetings        WebRTC room · captions · translation · chat
⬜  Recording + Storage  ffmpeg capture · S3 · presigned URLs
⬜  Billing              Stripe subscriptions · usage metering
⬜  Transcription        Whisper · speaker diarization · live captions
⬜  Perspective MOM      PerspectiveAgent · health score · action items
⬜  Pre-Meeting Brief    AI brief 60 min before every meeting
⬜  Knowledge Base       pgvector embeddings · semantic search · RAG
⬜  Integrations         Jira · Slack · Google Calendar
⬜  Enterprise           SSO/SAML · RBAC · audit logs
⬜  Scale + Mobile       Load testing · React Native app · GA launch
```

---

## Integrations (Coming Soon)

<div align="center">

**Jira** &nbsp;·&nbsp; **Slack** &nbsp;·&nbsp; **Google Calendar** &nbsp;·&nbsp; **Microsoft Teams** &nbsp;·&nbsp; **Notion** &nbsp;·&nbsp; **Linear**

</div>

---

## Get Started

> NEDHIVE AI is currently in active development. Early access is coming soon.

- ⭐ **Star this org** to follow our progress
- 🐛 **Found something?** Open an issue in the relevant repo
- 💬 **Want to collaborate?** Reach out at [hello@nedhive.ai](mailto:hello@nedhive.ai)

---

<div align="center">

Built with focus in 2025 · [nedhive.ai](https://nedhive.ai)

</div>
