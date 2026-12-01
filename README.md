# CyberSafe

CyberSafe is a cyber-safety awareness app with a quiz, Gemini-assisted scam checker, user dashboard, and admin analytics.

## Run locally

Requirements: Node.js 22 or later and npm.

1. Install dependencies:

   ```sh
   npm install
   ```

2. Create a `.env` file in the project root. Do not commit this file.

   ```env
   JWT_SECRET=replace-with-a-long-random-secret
   ADMIN_EMAIL=admin@example.com
   GEMINI_API_KEY=your-google-ai-studio-api-key
   ```

   Generate a secret locally with:

   ```sh
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

   Use the generated value for `JWT_SECRET`. Set `ADMIN_EMAIL` to the email address that should receive admin access. Leave it empty to disable admin access.

   Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/api-keys). The app uses `gemini-3.5-flash-lite` by default; quotas and model availability can change. If a model is busy, the app automatically tries `gemini-flash-lite-latest` and `gemini-2.5-flash-lite`. Set `GEMINI_MODEL` in `.env` to use a different first choice. Keep the key in `.env` only; never put it in frontend code or commit it. Restart the server after changing `.env`.

3. Start the server:

   ```sh
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000). Check [http://localhost:3000/api/status](http://localhost:3000/api/status) to confirm the backend is running.

The SQLite database is created locally as `cybersafe.db`.

## Start the project again later

Closing the terminal or VS Code stops the local server. To run the project again, reopen a terminal and run these commands from the project folder:

```powershell
cd "C:\Users\SHRUTHVIDH R GOWDA\Desktop\cyber"
npm start
```

Replace the path with your project folder if you moved it. Then open [http://localhost:3000](http://localhost:3000). If dependencies are missing, run `npm install` once before `npm start`. Keep your local `.env` file in the project folder; do not commit it. To stop the server, press **Ctrl+C** in the terminal.

## Admin demo login (one click)

For a local demo, add this line to `.env` and restart the server:

```env
DEMO_ADMIN=true
```

Then open `/login.html` (for example [http://localhost:3000/login.html](http://localhost:3000/login.html)) and click **One-click Admin Login (demo)**. It signs you in and opens the admin page at `/admin.html`.

Demo admin credentials (for the normal login form, if you prefer):

| Field    | Value                  |
| -------- | ---------------------- |
| Email    | `admin@cybersafe.demo` |
| Password | `Admin@12345`          |

The demo admin account is created automatically on startup when `DEMO_ADMIN=true`, and the one-click button appears for every visitor, including on Vercel. This is for demos only: anyone who opens the site can become admin. To switch it off, remove `DEMO_ADMIN` (on Vercel: `vercel env rm DEMO_ADMIN production`, then redeploy).

### Admin page

`/admin.html` shows total, open and resolved **complaints**, registered users, site visits and unique visitors. Two simple tools:

- **Resolve / Reopen** a complaint, and filter the list by All / Open / Resolved.
- **Export CSV** of all complaints.

Logged-in users file complaints from the **Submit a Complaint** form in the Help section of the landing page.

## Demo account workflow

There are no hard-coded demo usernames or passwords. Create accounts through **Login / Signup** in the app:

- **Regular demo account:** sign up with any unused email address and a password of at least 8 characters.
- **Admin demo account:** set `ADMIN_EMAIL` in `.env` to an email address you control, restart the server, then sign up with that exact email. The account receives admin access. If that account already exists, the server updates its role on startup.
- Log in using the email and password chosen during signup. The app saves the login token in the browser's local storage; use **Logout** to clear it.

Do not use a real user's password for a demo. Keep `.env`, passwords, tokens, and the local database out of Git. The project `.gitignore` excludes these local files.

## Scam checker and Gemini

When `GEMINI_API_KEY` is configured, scam checks send the submitted message to Google's Gemini API for contextual risk classification, evidence, and suggested next steps. Without a key, the app uses its local keyword-based checker. The result labels which mode was used. Gemini free-tier limits apply, and Google may use free-tier submitted content to improve its products; do not submit passwords, OTPs, or other sensitive information. AI output is not proof that a message is safe or fraudulent.

## API

The Express server provides registration and login, profile and dashboard data, quiz history and score storage, scam checks and history, and admin analytics. Protected endpoints require the bearer token returned by login or signup.

## Android

The Capacitor Android project is in `android/`. Its configured web asset directory is `www/`; when changing the frontend, ensure the app's web assets are updated before syncing or building the Android project.
