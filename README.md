# VAANIKHATA AI

**Your Business. Your Books. Your Voice.**

Multilingual, voice-first business management, customer katha ledger, and custom table register application powered by React, Express, Firebase, and Gemini AI.

## Live Website Deployment & Repository

- **Live App:** [https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-pre-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **Dev Preview:** [https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app](https://ais-dev-gdopcypxfzk2hda6usije7-605537782671.asia-southeast1.run.app)
- **GitHub Repository:** [https://github.com/SIDDARTHGHOUD0519/Vaanikatha](https://github.com/SIDDARTHGHOUD0519/Vaanikatha)

---

## Run with Docker (Recommended)

### Prerequisites
- [Docker](https://docs.docker.com/get-docker/) (Engine 24+ / Docker Desktop)
- [Docker Compose](https://docs.docker.com/compose/install/) (`docker compose` v2)

### 1. Clone and configure environment
```bash
git clone https://github.com/SIDDARTHGHOUD0519/Vaanikatha.git
cd Vaanikatha
cp .env.example .env
```
Edit `.env` and optionally set `GEMINI_API_KEY` to enable Voice AI transcription, intent parsing, TTS, and dynamic UI translation. If `GEMINI_API_KEY` is omitted, the application still starts cleanly and serves the full VAANIKHATA AI web interface.

### 2. Build and start the container
```bash
docker compose up --build
```
The Express + Vite production server builds `dist/` during the image build and serves the VAANIKHATA AI application on `0.0.0.0:3000`.

### 3. Open the application
- **Main App:** `http://localhost:3000`
- **Health Check:** `http://localhost:3000/api/health`

To stop the container:
```bash
docker compose down
```

---

## Local Node.js Quick Start (Without Docker)

```bash
npm install
cp .env.example .env
npm run dev
```

For production build & start locally (Node 22+):
```bash
npm run lint
npm run build
NODE_ENV=production npm start
```

---

## Documentation (`Readme/`)

- **[Full Project README](./Readme/README.md)** — Features, tech stack, repository structure, Docker & local setup.
- **[Deployment & GitHub Guide](./Readme/DEPLOYMENT.md)** — Live website deployment configuration, Docker hosting, and GitHub push checklist.
