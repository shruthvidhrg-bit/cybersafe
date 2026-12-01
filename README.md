# CyberSafe

**A cyber-safety and digital fraud awareness platform.** CyberSafe teaches people to recognise online scams, lets them check suspicious messages with AI, tests their knowledge with a quiz, and gives administrators a dashboard to track complaints and site activity.

**Live demo:** https://cyber-safe-app.vercel.app

## Features

| Area | What it does |
| --- | --- |
| **Learn** | Guides to common scams (UPI, phishing, fake calls, fake offers, QR codes, investment and impersonation scams) plus practical safety tips. |
| **Scam Checker** | Paste a suspicious SMS, email or message. Google Gemini rates the risk (High Risk / Suspicious / Low Risk), lists warning signs and suggests a next step. Falls back to a built-in keyword checker if the AI is unavailable. |
| **Quiz** | Eight-question cyber-safety quiz with instant scoring. Scores are saved for logged-in users. |
| **Dashboard** | Personal progress: quizzes taken, best and average score, scam-check history. |
| **Complaints** | Logged-in users can report a scam or problem from the Help section. |
| **Admin page** | Tracks total, open and resolved complaints, users and site visits. Admins can resolve or reopen complaints, filter them, and export CSV. |
| **Visitor tracking** | Anonymous visit counts and unique visitors, shown to admins. |

## Tech stack

- **Frontend:** HTML, CSS and vanilla JavaScript (no build step)
- **Backend:** Node.js and Express
- **Database:** libSQL / SQLite. [Turso](https://turso.tech) in production, a local file in development.
- **Auth:** JWT with bcrypt-hashed passwords
- **AI:** Google Gemini API
- **Hosting:** Vercel
- **Mobile:** Capacitor Android project in `android/`

## Project structure

```
cybersafe/
├── public/                 Frontend (served as static files)
│   ├── index.html          Landing page: learn, tips, scam checker, quiz, dashboard, help
│   ├── login.html          Login and signup page
│   ├── admin.html          Admin dashboard (complaints, stats)
│   └── assets/             Images (logo)
├── server/
│   └── index.js            Express API, auth, database setup
├── android/                Capacitor Android project
├── capacitor.config.json   Capacitor config (web assets come from public/)
├── vercel.json             Vercel deployment configuration
├── package.json
└── README.md
```

## Getting started

**Requirements:** Node.js 22 or later and npm.

1. **Clone and install**

   ```sh
   git clone https://github.com/shruthvidhrg-bit/cybersafe.git
   cd cybersafe
   npm install
   ```

2. **Create a `.env` file** in the project root. Never commit it.

   ```env
   JWT_SECRET=replace-with-a-long-random-secret
   GEMINI_API_KEY=your-google-ai-studio-api-key
   ADMIN_EMAIL=you@example.com
   DEMO_ADMIN=true
   ```

   Generate a secret with:

   ```sh
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

3. **Start the server**

   ```sh
   npm start
   ```

4. **Open** http://localhost:3000. Check http://localhost:3000/api/status to confirm the backend is running. If port 3000 is busy, set another one: `PORT=4173 npm start` (macOS/Linux) or `$env:PORT=4173; npm start` (PowerShell).

A local database file, `cybersafe.db`, is created automatically.

### Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `JWT_SECRET` | Yes | Secret used to sign login tokens. |
| `GEMINI_API_KEY` | No | Google AI Studio key. Without it, the keyword-based checker is used. |
| `GEMINI_MODEL` | No | First-choice model. Default `gemini-3.5-flash-lite`. If a model is busy, the app tries `gemini-flash-lite-latest` and `gemini-2.5-flash-lite`. |
| `ADMIN_EMAIL` | No | The account that signs up with this email becomes admin. |
| `DEMO_ADMIN` | No | `true` enables the one-click demo admin login (see below). |
| `TURSO_DATABASE_URL` | No | Turso database URL. If unset, a local `cybersafe.db` file is used. |
| `TURSO_AUTH_TOKEN` | No | Turso access token, used with `TURSO_DATABASE_URL`. |
| `PORT` | No | Server port. Default `3000`. |

## Demo admin login

With `DEMO_ADMIN=true`, the login page shows a **One-click Admin Login (demo)** button that signs in and opens `/admin.html`. The demo account is created automatically on startup.

| Field | Value |
| --- | --- |
| Email | `admin@cybersafe.demo` |
| Password | `Admin@12345` |

> **Demo use only.** When enabled, anyone who opens the site can become admin. Leave `DEMO_ADMIN` unset in any real deployment. To switch it off on Vercel: `vercel env rm DEMO_ADMIN production`, then redeploy.

To use a real admin account instead, set `ADMIN_EMAIL` and sign up with that exact email.

## Deployment (Vercel)

The app runs on Vercel as a single Node function. Vercel's filesystem is temporary, so a hosted database is required.

1. Create a free Turso database and generate a read/write token.
2. Add the environment variables to the Vercel project (`JWT_SECRET`, `GEMINI_API_KEY`, `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, and optionally `ADMIN_EMAIL`):

   ```sh
   vercel env add JWT_SECRET production
   ```

3. Deploy:

   ```sh
   vercel deploy --prod
   ```

## API overview

Protected endpoints need the `Authorization: Bearer <token>` header returned by login or signup.

| Endpoint | Access | Purpose |
| --- | --- | --- |
| `POST /api/register`, `POST /api/login` | Public | Create an account / log in. |
| `GET /api/me`, `GET /api/dashboard` | User | Profile and progress. |
| `POST /api/quiz-score`, `GET /api/quiz-history` | User | Save and list quiz results. |
| `POST /api/check-scam`, `GET /api/scam-history` | User | Analyse a message and list past checks. |
| `POST /api/complaints` | User | Submit a complaint. |
| `POST /api/visit` | Public | Record a site visit. |
| `GET /api/admin/stats`, `/users`, `/complaints`, `/activity`, `/quiz-analytics`, `/scam-analytics` | Admin | Dashboard data. |
| `PATCH /api/admin/complaints/:id` | Admin | Resolve or reopen a complaint. |

## Security and privacy notes

- Passwords are hashed with bcrypt. Login tokens expire after 7 days.
- Keep `.env`, tokens and the local database out of Git. The `.gitignore` already excludes them.
- When Gemini is enabled, submitted messages are sent to Google's Gemini API, and free-tier content may be used to improve Google products. Do not submit passwords, OTPs or other sensitive information.
- AI output is not proof that a message is safe or fraudulent. Always verify requests through an official channel.

## Android

The Capacitor Android project lives in `android/` and uses `public/` as its web asset directory. After changing the frontend, run `npx cap sync android` to copy the updated files into the Android app.

## Reporting cyber fraud (India)

Call the national cyber-crime helpline **1930** or report online at https://cybercrime.gov.in/. If you suspect financial fraud, contact your bank immediately.
