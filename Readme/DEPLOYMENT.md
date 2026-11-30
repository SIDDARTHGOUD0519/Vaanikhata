# Live Website Deployment & GitHub Guide

## Live Deployment URLs

- **Production / Shared Live Website:** [https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **Development Preview URL:** [https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)

---

## Architecture Overview for Hosting

VAANIKHATA AI runs as a unified full-stack Node.js + Express application (`server.ts`):
- **Development (`npm run dev`):** Express mounts Vite in middleware mode on port `3000`.
- **Production (`npm run build && npm start`):** Vite compiles the frontend bundle into `dist/`, and Express serves `dist/` alongside `/api/*` routes on `process.env.PORT || 3000`.

### Server Endpoints
- `GET /api/health` — Health check (`{ ok: true, service: "VAANIKHATA AI" }`)
- `POST /api/voice/transcribe` — Audio transcription (requires Firebase `Authorization: Bearer <idToken>`)
- `POST /api/voice/interpret` — Multilingual voice intent & response generation (requires Firebase Auth)
- `POST /api/voice/tts` — Voice AI audio synthesis (requires Firebase Auth)
- `POST /api/i18n/translate` — Dynamic UI dictionary translation for non-bundled languages

---

## Deploying with Docker & Docker Compose

1. Ensure `.env` exists (optional — defaults work cleanly without crashing if `GEMINI_API_KEY` is omitted):
   ```bash
   cp .env.example .env
   ```
2. Build and start the container on port `3000`:
   ```bash
   docker compose up --build
   ```
3. Verify the main VAANIKHATA AI UI at `http://localhost:3000` and health check at `http://localhost:3000/api/health`.

## Deploying to Cloud Run / Node.js Hosting

1. **Build the frontend assets:**
   ```bash
   npm install
   npm run lint
   npm run build
   ```
2. **Set runtime environment variables on your host (never hardcode secrets):**
   - `NODE_ENV=production`
   - `PORT=3000` (or platform-injected `PORT`)
   - `GEMINI_API_KEY=<your-gemini-api-key>`
   - `APP_URL=<your-deployed-https-url>`
3. **Start the production server:**
   ```bash
   npm start
   ```
4. **Deploy Firestore Security Rules:**
   Deploy `firestore.rules` to your Firebase project so authenticated users remain strictly isolated by `request.auth.uid`.
5. **Authorize Domain in Firebase Auth:**
   Add your live deployment domain (`ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app` or your custom domain) under **Firebase Console -> Authentication -> Settings -> Authorized domains**.

---

## Publishing to GitHub

1. **Verify `.gitignore` excludes secrets & build output:**
   `.env`, `.env.*` (except `.env.example`), `secrets/`, `*.pem`, `*.key`, `*service-account*.json`, `credentials*.json`, `node_modules/`, and `dist/` are ignored in `.gitignore`.
   > Double-check before pushing that no private `.env` or credential files are staged (`git status`).
2. **Stage and push changes to GitHub:**
   ```bash
   git add .
   git commit -m "Add production Docker, Compose, env, and deployment documentation"
   git push origin main
   ```
3. **Verify Live Link in Repository:**
   Add [https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app) to your GitHub repository's **About -> Website** field for one-click access.
