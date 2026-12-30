<div align="center">

# Velora

### Gamified daily mission platform turning consistent action into RPG-style XP, coins, streaks, and admin-reviewed progress

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-22D3EE?style=for-the-badge&logo=vercel&logoColor=F4F7FF&labelColor=060B16)](https://velora-game-sigma.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-3B82F6?style=for-the-badge&logo=next.js&logoColor=F4F7FF&labelColor=060B16)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-10B981?style=for-the-badge&logo=supabase&logoColor=F4F7FF&labelColor=060B16)](https://supabase.com/)
[![PWA](https://img.shields.io/badge/PWA-Installable-8B5CF6?style=for-the-badge&labelColor=060B16)](https://velora-game-sigma.vercel.app)

[Live Demo](https://velora-game-sigma.vercel.app) · [Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Tech Stack](#tech-stack)

</div>

---

## Overview

**Velora** is a full-stack daily mission game built around real accountability. Players complete daily tasks, submit text or photo proof, keep streaks alive, and climb a leaderboard. Every reward—XP, coins, levels, roles, and approvals—is strictly computed and written **server-side**, never trusted from the browser. A new mission publishes automatically every **24 hours**.

| Item | Value |
| :--- | :--- |
| **Auto Mission Cycle** | Every 24 hours (hourly Vercel cron) |
| **Mission Rotation** | 16 built-in missions across 4 difficulties |
| **Login Reward Cycle** | 7-day escalating coin calendar |
| **Achievements** | 7 unlockable milestones |
| **Upload Limits** | 5 MB mission proof · 2 MB avatars |

---

## Features

### Player Experience
- **Home Dashboard**: Live level, XP progress bar, coin balance, streak tracker, and today's mission.
- **Mission Submissions**: Text notes and photo proof uploads (JPG, PNG, WEBP up to 5 MB) stored in Supabase Storage.
- **Daily Login Calendar**: Claim escalating coins across a 7-day cycle.
- **Progression & Social**: Unlockable achievements, real-time notifications, and leaderboard ranked by XP, missions, coins, or streak.
- **Reward Catalog & PWA**: Coin reward shop (with admin "coming soon" toggle) and installable home-screen experience for iOS & Android.

### Admin Control Panel
- **Review Queue**: Approve or reject submissions with optional bonus XP and coins.
- **Mission Management**: Create, edit, duplicate, delete, and assign missions to everyone or specific players (including first-player bonus and first-only close modes).
- **Platform Operations**: User roles, suspensions, password resets, reward cards with photos, achievement editor, notification sender, settings, and activity log.

---

## Game Systems

### Core Loop

| Step | What Happens |
| :--- | :--- |
| **1. Mission Live** | Auto-published every 24 hours from a 16-mission rotation, or manually by an admin |
| **2. Player Submits** | Note plus optional/required photo proof |
| **3. Admin Reviews** | Approve or reject, with optional bonus XP and coins |
| **4. Server Rewards** | XP, coins, streak, and achievements granted strictly server-side |

### Default Mission Rewards

| Difficulty | XP | Coins |
| :--- | :---: | :---: |
| **Easy** | 25 | 10 |
| **Medium** | 50 | 25 |
| **Hard** | 100 | 50 |
| **Legendary** | 200 | 100 |

### Achievements

| Achievement | Requirement |
| :--- | :--- |
| **First mission** | 1 completed mission |
| **Ten missions** | 10 completed missions |
| **Fifty missions** | 50 completed missions |
| **Seven-day streak** | Longest streak of 7 |
| **Streak legend** | Longest streak of 30 |
| **Level 10** | Reach level 10 |
| **Coin collector** | Earn 500 coins |

---

## Architecture

```text
Velora-Game/
├── src/
│   ├── app/
│   │   ├── (auth)/             # Login, register, password reset
│   │   ├── (game)/             # Home, missions, rewards, ranks, profile
│   │   ├── admin/              # Review queue & full management dashboard
│   │   ├── api/daily-mission/  # 24-hour automated mission publisher
│   │   └── auth/callback/      # Supabase OAuth/Auth callback
│   ├── components/             # Shells, forms, and UI icons
│   └── lib/                    # Auth, server actions, missions & rewards logic
├── supabase/migrations/        # Schema, RLS security rules & storage setup
├── public/                     # Brand mark, PWA icons & service worker
└── vercel.json                 # Hourly cron schedule
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | Next.js 16 (App Router) | Server actions, API routes & SSR |
| **UI Library** | React 19 + Tailwind CSS 4 | Responsive mobile-first UI |
| **Language** | TypeScript 5 | End-to-end type safety |
| **Auth & Database** | Supabase Auth + PostgreSQL | Accounts, sessions & server-enforced rewards |
| **Storage** | Supabase Storage | Avatars, mission proof & reward images |
| **Hosting & Cron** | Vercel | Deployment & hourly mission check |

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18` and **npm**
- A [Supabase](https://supabase.com) project

### Installation

```bash
# Clone repository
git clone https://github.com/martinwassimx/Velora-Game.git
cd Velora-Game

# Install dependencies
npm install
```

### Environment Variables & Database

1. Run `supabase/migrations/001_initial.sql` in the **Supabase SQL Editor**.
2. Copy `.env.example` to `.env.local` and fill in:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   ```
3. In Supabase Auth, add `http://localhost:3000/auth/callback` as a redirect URL.

### Run & Promote Admin

```bash
npm run dev  # Open http://localhost:3000
```

Register an account, then promote it to admin in Supabase SQL Editor:

```sql
select set_config('app.trusted_write', 'on', true);

update public.profiles
set role = 'admin'
where email = 'you@example.com';
```

Sign in again and visit `/admin`.

---

## License

All Rights Reserved © 2026 **Martin Wassim**.

---

<div align="center">

**[Portfolio](https://www.martinx.work/) · [GitHub](https://github.com/martinwassimx) · [LinkedIn](https://www.linkedin.com/in/martin-wassim/) · [Systemize EG](https://www.systemize-eg.tech/) · [Email](mailto:martinwassims@gmail.com)**

<sub>Built & maintained by <b>Martin Wassim</b> · © 2026</sub>

</div>
