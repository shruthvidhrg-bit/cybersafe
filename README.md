# CyberSafe

CyberSafe is a cyber-safety awareness app with a quiz, rule-based scam checker, user dashboard, and admin analytics.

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
   ```

   Generate a secret locally with:

   ```sh
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

   Use the generated value for `JWT_SECRET`. Set `ADMIN_EMAIL` to the email address that should receive admin access. Leave it empty to disable admin access.

3. Start the server:

   ```sh
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000). Check [http://localhost:3000/api/status](http://localhost:3000/api/status) to confirm the backend is running.

The SQLite database is created locally as `cybersafe.db`.

## Demo account workflow

There are no hard-coded demo usernames or passwords. Create accounts through **Login / Signup** in the app:

- **Regular demo account:** sign up with any unused email address and a password of at least 8 characters.
- **Admin demo account:** set `ADMIN_EMAIL` in `.env` to an email address you control, restart the server, then sign up with that exact email. The account receives admin access. If that account already exists, the server updates its role on startup.
- Log in using the email and password chosen during signup. The app saves the login token in the browser's local storage; use **Logout** to clear it.

Do not use a real user's password for a demo. Keep `.env`, passwords, tokens, and the local database out of Git. The project `.gitignore` excludes these local files.

## API

The Express server provides registration and login, profile and dashboard data, quiz history and score storage, scam checks and history, and admin analytics. Protected endpoints require the bearer token returned by login or signup.

## Android

The Capacitor Android project is in `android/`. Its configured web asset directory is `www/`; when changing the frontend, ensure the app's web assets are updated before syncing or building the Android project.
