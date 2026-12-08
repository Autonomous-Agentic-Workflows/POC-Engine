# POC-Engine (ProvenanceChain)

ProvenanceChain is a "Creator Proof of Work and Supply Ledger" prototype. It lets a creator timestamp a proof of concept as a hash-chained record, simulate tampering, verify proofs publicly, track supply-chain / IoT sensor events, and run Gemini-powered novelty and terms-of-service audits on a submitted work. It was scaffolded in Google AI Studio (`metadata.json`).

The "blockchain" is implemented in client code (`src/crypto/blockchain.ts`); it is a demo ledger, not a connection to a public chain (based on code review, unverified at runtime).

## Tech stack

- TypeScript, React 19, Vite 6, Tailwind CSS 4
- Express 4 server (`server.ts`) that also hosts Vite in dev mode
- `@google/genai` (Gemini; server code uses the `gemini-3.7-flash` model id)
- Firebase JS SDK (config file `firebase-applet-config.json` is in the repo; its contents are not reproduced here)
- Google Drive sync client code (`src/services/googleDriveApi.ts`, `googleDriveAuth.ts`)
- `motion`, `lucide-react`, `canvas-confetti`
- Bun lockfile committed (`bun.lock`)

## Prerequisites

- Node.js (version not pinned in the repo, unverified)
- A Gemini API key to get AI analysis (otherwise the server returns canned fallback analysis)

## Install

```bash
npm install   # or: bun install
```

## Configuration

Copy `.env.example` to `.env` (names only):

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Gemini API access for `/api/gemini/*` endpoints |
| `APP_URL` | URL where the app is hosted (injected by AI Studio / Cloud Run) |

Google Drive and Firebase settings are read by the client code; the exact variable names were not verified (unverified). Never commit real values.

## Run

```bash
npm run dev      # tsx server.ts -> http://localhost:3000 (binds 0.0.0.0:3000)
npm run build    # vite build + esbuild bundles server.ts to dist/server.cjs
npm start        # node dist/server.cjs (set NODE_ENV=production to serve dist/)
npm run lint     # tsc --noEmit
```

Scripts come from `package.json` and were not executed while writing this README (unverified).

## API (server.ts)

| Method and path | What it does |
| --- | --- |
| `GET /api/health` | Status and whether a Gemini key is set |
| `POST /api/gemini/analyze-poc` | Novelty / prior-art analysis of a submitted proof of concept |
| `POST /api/gemini/tos-audit` | Terms-of-service compliance audit of a proof |

Without `GEMINI_API_KEY` both endpoints return a static fallback response. The legal and IP text they produce is AI-generated or canned and is not legal advice.

## Testing

No tests exist in the repo. A GitHub Actions workflow is present at `.github/workflows/pipeline.yml` (contents not reviewed in detail).

## Project layout

```
server.ts                      Express API + Vite middleware
firebase-applet-config.json    Firebase client config (keep out of docs; review for secrets)
metadata.json, index.html, vite.config.ts, tsconfig.json
src/
  App.tsx, main.tsx, types.ts
  crypto/blockchain.ts         Hash-chained ledger logic
  data/sampleProofs.ts         Sample data
  services/                    googleDriveApi, googleDriveAuth, supplyChainIoT
  components/                  ProofCreatorModal, ProofCertificateModal, ProofTimeline,
                               BlockchainExplorer, PublicVerifier, TamperSimulator,
                               SupplyChainTracker, AiNoveltyAuditor,
                               GoogleDriveSyncModal, GoogleTosShield, Header
.github/workflows/pipeline.yml CI workflow
```

## Status

Prototype. Treat it as a demo: proofs are not anchored on a public blockchain, and AI-generated legal assessments are informational only.
