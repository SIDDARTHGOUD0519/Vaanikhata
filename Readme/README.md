# VAANIKHATA AI

**Your Business. Your Books. Your Voice.**

VAANIKHATA AI is a full-stack, multilingual, voice-first business ledger, customer katha, and custom register management web application built with React, TypeScript, Tailwind CSS, Express, Firebase Authentication, Cloud Firestore, and Gemini AI.

## Live Website Deployment

- **Live Web App:** [https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **Development Preview:** [https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)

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
- **Backend API:** Node.js, Express 4 (`server.ts`)
- **AI Integration:** `@google/genai` (server-side proxy routes `/api/voice/transcribe`, `/api/voice/interpret`, `/api/voice/tts`, `/api/i18n/translate`)
- **Auth & Database:** Firebase Authentication & Cloud Firestore

---

## Project Structure

```text
.
├── Readme/
│   ├── README.md              # GitHub documentation & overview
│   └── DEPLOYMENT.md          # Live website deployment & GitHub setup guide
├── README.md                  # Root GitHub landing README
├── server.ts                  # Express server + Vite dev middleware + Gemini API routes
├── index.html                 # HTML entry point & multilingual font imports
├── metadata.json              # App metadata & capabilities
├── firestore.rules            # UID-isolated Firestore security rules
├── firebase-blueprint.json    # Firestore data model blueprint
├── .env.example               # Required environment variable template
├── package.json               # Scripts & dependencies
└── src/
    ├── App.tsx                # Root app shell, routing, voice orchestration
    ├── types.ts               # Shared TypeScript domain interfaces
    ├── index.css              # Tailwind CSS entry & RTL typography rules
    ├── i18n/                  # Global I18nProvider, 21 languages, 13 built-in dicts
    ├── lib/                   # Firebase initialization & Firestore service layer
    └── components/            # AuthScreen, HomePage, BusinessDashboard, Katha, Tables, Reports, etc.
```

---

## Local Development Setup

### 1. Prerequisites
- Node.js 20+ (Node 22 recommended)
- npm
- A Firebase project with Email/Password Auth & Cloud Firestore enabled
- A Gemini API key (`GEMINI_API_KEY`)

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your credentials (never commit `.env`):
```bash
cp .env.example .env
```

Required variables:
- `GEMINI_API_KEY` — Server-side Gemini API key used in `server.ts`.
- `APP_URL` — Public URL of the running application.

Ensure `firebase-applet-config.json` is configured with your Firebase Web SDK project details and deploy `firestore.rules` to your Firestore database.

### 4. Run Development Server
Starts Express + Vite middleware on port `3000`:
```bash
npm run dev
```

### 5. Typecheck & Production Build
```bash
npm run lint
npm run build
npm start
```
