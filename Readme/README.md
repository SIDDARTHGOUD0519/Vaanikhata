# VAANIKHATA AI

**Your Business. Your Books. Your Voice.**

VAANIKHATA AI is a full-stack, multilingual, voice-first business ledger, customer katha, and custom register management web application built with React, TypeScript, Tailwind CSS, Express, Firebase Authentication, Cloud Firestore, and Gemini AI.

## Live Website Deployment & Repository

- **Live Web App:** [https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **Development Preview:** [https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **GitHub Repository:** [https://github.com/SIDDARTHGHOUD0519/Vaanikatha](https://github.com/SIDDARTHGHOUD0519/Vaanikatha)

> For complete GitHub publishing and production deployment instructions, see [`DEPLOYMENT.md`](./DEPLOYMENT.md).

---

## Key Features

- **Multi-Business Isolation:** Create and manage multiple independent businesses, each with its own customer index, customer katha accounts, transactions, custom registers, settings, and reports.
- **Customer Index & Katha Ledgers:** Track credit (`baki`/`udhar`), payments, sales, expenses, and customer account balances with per-customer page numbers and history.
- **Custom Table Builder & Formulas:** Create custom registers from templates or from scratch with typed columns (`text`, `number`, `currency`, `date`, `formula`), live formula evaluation, totals, and CSV export.
- **Multilingual Voice-First AI Assistant:**
  - Real microphone audio recording and server-side transcription, intent parsing, and text-to-speech powered by `@google/genai` (`server.ts`).
  - Understands Tamil, Hindi, Telugu, English, Kannada, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Odia, Assamese, Urdu, and mixed regional speech (Tenglish, Hinglish, Tanglish).
  - Responds and speaks back in the user's spoken language without overwriting saved display language settings.
- **21-Language Global Localization:**
  - Instant switching across 13 built-in Indian language dictionaries (`en-IN`, `ta-IN`, `hi-IN`, `te-IN`, `kn-IN`, `ml-IN`, `mr-IN`, `bn-IN`, `gu-IN`, `pa-IN`, `or-IN`, `as-IN`, `ur-IN`) plus on-demand Gemini UI translation for 8 additional scheduled languages (`ne-IN`, `kok-IN`, `mai-IN`, `sa-IN`, `sd-IN`, `ks-IN`, `doi-IN`, `mni-IN`).
  - Automatic RTL layout support (`dir="rtl"`) for Urdu, Sindhi, and Kashmiri.
- **Reports & JSON Backup:** Financial summaries per business and exportable/restorable JSON backups.
- **Secure Authentication & Cloud Sync:** Firebase Authentication + per-user UID-isolated Cloud Firestore security rules (`firestore.rules`).

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS 4, Lucide Icons, Motion
- **Backend API:** Node.js 22, Express 4 (`server.ts`)
- **AI Integration:** `@google/genai` (server-side proxy routes `/api/voice/transcribe`, `/api/voice/interpret`, `/api/voice/tts`, `/api/i18n/translate`)
- **Auth & Database:** Firebase Authentication & Cloud Firestore
- **Containerization:** Docker (multi-stage Node 22 Alpine build) & Docker Compose (`3000:3000`)

---

## Project Structure

```text
.
├── Dockerfile                 # Multi-stage production container (vite build + node server.ts)
├── docker-compose.yml         # Compose service mapping 3000:3000
├── .dockerignore              # Excludes local artifacts and secrets from Docker build
├── .env.example               # Environment variable template with safe placeholders
├── .gitignore                 # Excludes .env, secrets, private keys, and build artifacts
├── README.md                  # Root GitHub landing README
├── Readme/
│   ├── README.md              # Full documentation & setup overview
│   └── DEPLOYMENT.md          # Live website deployment & GitHub setup guide
├── server.ts                  # Express server + Vite dev middleware + Gemini API routes (0.0.0.0:3000)
├── index.html                 # HTML entry point & multilingual font imports
├── metadata.json              # App metadata & capabilities
├── firestore.rules            # UID-isolated Firestore security rules
├── firebase-blueprint.json    # Firestore data model blueprint
├── package.json               # Scripts (dev, build, start, lint) & dependencies
└── src/
    ├── App.tsx                # Root app shell, routing, voice orchestration
    ├── types.ts               # Shared TypeScript domain interfaces
    ├── index.css              # Tailwind CSS entry & RTL typography rules
    ├── i18n/                  # Global I18nProvider, 21 languages, 13 built-in dicts
    ├── lib/                   # Firebase initialization & Firestore service layer
    └── components/            # AuthScreen, HomePage, BusinessDashboard, Katha, Tables, Reports, etc.
```

---

## Docker Installation & Startup (Recommended)

### 1. Install Docker
- **macOS / Windows:** Install [Docker Desktop](https://docs.docker.com/desktop/) (includes Docker Compose v2).
- **Linux:** Install Docker Engine and the Compose plugin (`docker compose`), then verify:
  ```bash
  docker --version
  docker compose version
  ```

### 2. Configure Environment (Optional for UI Boot)
```bash
cp .env.example .env
```
- `GEMINI_API_KEY`: Optional at boot; required only when calling Voice AI (`/api/voice/*`) or dynamic translation (`/api/i18n/translate`). The server will not crash if omitted.
- `APP_URL`: Public/local URL (defaults to `http://localhost:3000`).
- `PORT`: Server port (defaults to `3000`).

### 3. Build and Start VAANIKHATA AI
```bash
docker compose up --build
```
Access the running VAANIKHATA AI web application at **`http://localhost:3000`** (health check at `http://localhost:3000/api/health`).

Run in detached mode:
```bash
docker compose up -d --build
```
Stop containers:
```bash
docker compose down
```

---

## Local Development Setup (Without Docker)

### 1. Prerequisites
- Node.js 22+
- npm
- A Firebase project with Email/Password Auth & Cloud Firestore enabled
- A Gemini API key (`GEMINI_API_KEY`) for Voice AI features

### 2. Install & Run
```bash
npm install
cp .env.example .env
npm run dev
```
Starts Express + Vite dev middleware on `http://0.0.0.0:3000`.

### 3. Typecheck & Production Build
```bash
npm run lint
npm run build
NODE_ENV=production npm start
```
