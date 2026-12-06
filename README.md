<div align="center">

<img src="docs/hero.svg" alt="SAARTHI: a rotating rangoli behind a chat where the question I lost my PAN card cycles through English, Hindi, Tamil and Bengali and gets three verified steps" width="100%">

[![Open the app](https://img.shields.io/badge/▶_Open_the_app-saarthi--rouge.vercel.app-ff9933?style=for-the-badge)](https://saarthi-rouge.vercel.app)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-WebGL_globe-000?style=flat-square&logo=threedotjs)
![Node](https://img.shields.io/badge/Node-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

<h3 align="center">🪔 Get any Indian government service done, step by step, in your own language.</h3>

<p align="center">Ask in text or voice, check documents, find schemes you qualify for, and track deadlines.<br><sub>Independent project, not affiliated with the Government of India.</sub></p>

## 🌼 How an answer is built

```mermaid
flowchart LR
  Q(["🗣️ Question<br/>text or voice, any of 13 languages"]) --> C{{"🧭 Classifier<br/>(works offline)"}}
  C --> K[("📚 Verified catalog<br/>24 services · portals · helplines")]
  C --> L["🤖 LLM with failover<br/>Groq · NVIDIA · OpenRouter · Gemini · OpenAI · Ollama"]
  K --> A["✅ Answer: steps + verified link"]
  L --> A
  A --> R(["🔊 Read aloud · follow-ups"])
  classDef a fill:#fff3d6,stroke:#ff9933,stroke-width:2px,color:#6b3a00
  classDef b fill:#dff3f1,stroke:#0b6e6e,stroke-width:2px,color:#06403f
  classDef c fill:#fde3ee,stroke:#c2185b,stroke-width:2px,color:#6b0b32
  linkStyle default stroke:#ffb703,stroke-width:2px
  class Q,R a
  class C,K b
  class L,A c
```

URLs and helplines come only from the curated catalog, so the model cannot invent a link. With no API key the app still answers from the catalog.

## 🪷 Features

| | |
|---|---|
| **AI assistant** | Understands requests in 13 Indian languages and Hinglish, keeps conversation context, and suggests follow-up questions. |
| **Verified official links** | Portals and helplines come from a curated catalog (`server/services/catalog.js`), never from the model, so a URL can't be hallucinated. |
| **Voice in, voice out** | Speech input and read-aloud in the user's language (Web Speech API, no extra service). |
| **Document check** | Upload a photo or PDF: SAARTHI reads the fields, flags problems and expiry, and says what the document is useful for. Aadhaar numbers are always masked and files are never stored. |
| **Scheme finder** | Matches the profile against 19 central schemes (PM-KISAN, PM-JAY, NSP, APY, Mudra, SVANidhi…). Deterministic rules, instant, works without AI. |
| **Letters & RTI drafter** | RTI applications, grievances, lost-document police reports, cyber-fraud complaints, consumer notices and general applications. Templates work offline; AI only polishes and translates them. Missing details stay highlighted, never invented. Print/PDF, copy, `.txt`, WhatsApp. |
| **Services directory** | All 24 services by category, each with steps, documents, fees, verified portal, helpline and a "nearest office" Maps link. |
| **Document vault** | Save checked documents (details only, never files); expiry dates become tracker reminders. |
| **Tracker** | Renewals and deadlines with `.ics` calendar reminders. |
| **Command palette** | ⌘K / Ctrl+K to jump to any service or tool, or ask the assistant directly. |
| **Any AI provider** | Groq, NVIDIA NIM, OpenRouter, Gemini, OpenAI, Ollama or any OpenAI-compatible endpoint, with automatic failover. |
| **Offline mode** | With no API key the app still works, using the verified catalog. |
| **Privacy by design** | Profile, chats and tracker live in `localStorage`. The API is stateless and has no database. |
| **Premium 3D interface** | Three.js landing page: shader-based dot-matrix Earth with India in the tricolour, travelling data arcs between 14 cities, Fresnel atmosphere, bloom post-processing and scroll-choreographed camera. Dark glass design system, cursor spotlights, scroll reveals; auto-degrades on low-end phones and honours reduced motion. Installable PWA. |

## 🪟 A look at the live landing page

<div align="center">
<table>
<tr><td bgcolor="#fff3d6" align="center"><sub>🟠 🟡 🟢 &nbsp; <b>saarthi-rouge.vercel.app</b></sub></td></tr>
<tr><td bgcolor="#fffaf0" align="center"><img src="docs/globe.gif" alt="The live landing page: a WebGL dot-matrix globe with India in the tricolour (real capture, sped up)" width="640"></td></tr>
</table>
<sub>Real capture of the live landing page, sped up.</sub>
</div>

## 🚀 Quick start

```bash
npm install
cp server/.env.example server/.env   # add at least one key (or none, for offline mode)
npm run api                           # API on http://localhost:3001
npm run dev                           # UI on http://localhost:5173 (proxies /api)
```

Production locally: `npm run build && npm start` serves the UI and API on port 3001.

## 🤖 AI providers

Set **any one** key. Several keys form a failover chain, tried in this order (override with `LLM_PROVIDERS=nvidia,groq`).

| Provider | Env var | Default model (override with `<PROVIDER>_MODEL`) |
|---|---|---|
| Groq (free tier) | `GROQ_API_KEY` | `llama-3.3-70b-versatile` · vision `llama-4-scout` |
| NVIDIA NIM (free credits) | `NVIDIA_API_KEY` | `meta/llama-3.3-70b-instruct` · vision `llama-4-maverick` |
| OpenRouter | `OPENROUTER_API_KEY` | `meta-llama/llama-3.3-70b-instruct` · vision `gemini-2.5-flash` |
| Google Gemini (free tier) | `GEMINI_API_KEY` | `gemini-2.5-flash` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local) | `OLLAMA_BASE_URL` | `llama3.2` |
| Anything OpenAI-compatible | `LLM_BASE_URL` + `LLM_API_KEY` + `LLM_MODEL` | — |

Document reading needs a vision-capable model (`<PROVIDER>_VISION_MODEL`). PDFs with a text layer work with any model.

## ☁️ Deploy

**Vercel** (UI on the CDN, API as one serverless function):

```bash
vercel --prod
vercel env add GROQ_API_KEY production   # or NVIDIA_API_KEY, GEMINI_API_KEY…
vercel --prod                            # redeploy so the key takes effect
```

**Docker** (Render, Railway, Fly, any VPS):

```bash
docker build -t saarthi . && docker run -p 3001:3001 -e GROQ_API_KEY=... saarthi
```

## 🔌 API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Status and configured providers |
| POST | `/api/chat` | `{ message, history[], profile }` → answer, workflow, verified service info, follow-ups |
| POST | `/api/workflow` | `{ workflow, profile }` → personalised step-by-step guide |
| POST | `/api/schemes` | `{ profile }` → matched schemes |
| GET | `/api/drafts/types` | Letter types and their form fields |
| POST | `/api/drafts` | `{ type, details, profile }` → formatted letter, submission steps |
| POST | `/api/document/analyze` | multipart `file` (PDF/JPG/PNG/WEBP, ≤ 4 MB) → extracted fields, issues, expiry |
| GET | `/api/services` | Categories + all services with steps and office links |

## 🗂️ Project layout

```
api/index.js              Vercel entry (wraps the Express app)
server/index.js           Express app: security, validation, routes, static hosting
server/services/llm.js    Provider-agnostic OpenAI-compatible client with failover
server/services/catalog.js Verified services, helplines, scheme rules, offline classifier
server/services/assistant.js Chat / workflow / document logic (AI + offline fallback)
server/services/drafts.js  Letter & RTI templates (+ optional AI polish)
server/test/              node:test suite (npm test)
src/components/Scene3D.jsx WebGL globe (shaders, bloom, scroll choreography)
src/styles.css            Design system (single stylesheet)
src/                      React 19 + Vite frontend
```

## ✅ Quality

- `npm test` runs the API tests: classifier, scheme rules, Aadhaar masking, JSON repair, provider failover against a fake server, validation and endpoints.
- `npm run lint` runs oxlint.
- Security: Helmet CSP, rate limits (general and uploads), input size limits, in-memory uploads only, no secrets in the client.

## 📜 Disclaimer

SAARTHI is an independent assistant and is not affiliated with the Government of India. Answers and scheme matches are guidance; always confirm on the official portal. Catalog last reviewed: October 2026.
