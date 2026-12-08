# Politrack

Anti-corruption intelligence dashboard prototype: entity risk screening, a relationship graph, case management, alerts, public complaint filing and tracking, and AI-assisted analysis.

Live demo: https://anticorruption-lyart.vercel.app

> **Data is simulated.** The case, graph and AI-analysis services read from `src/services/mock-data.ts`. No real people, companies or cases are included, and nothing here is evidence of wrongdoing.

## Stack

Next.js (App Router), React, Zustand, Recharts, Cytoscape (network graph), Leaflet (maps), `@react-pdf/renderer` (case and complaint reports), Vercel AI SDK with LangGraph for the AI analysis routes.

## Routes

| Area | Routes |
| :--- | :--- |
| Public | `/report` (file a complaint), `/track` (track a complaint) |
| Platform | `/dashboard`, `/network`, `/investigations`, `/investigations/[id]`, `/alerts`, `/settings` |
| Auth | `/login` |
| API | `src/app/api/**` (entities, graph, cases, alerts, complaints, screening, reports, ai) |

## Run locally

```bash
npm install
cp .env.example .env.local
npm run dev                  # http://localhost:3000
```

`npm run build` and `npm run lint` are the other scripts. There is no test suite yet.

## Environment variables

| Variable | Used for |
| :--- | :--- |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Gemini provider for AI analysis |
| `GROQ_API_KEY` | Groq provider for AI analysis |
| `NEXT_PUBLIC_API_URL` | API base URL for the client (defaults to `/api`) |

Each AI provider is enabled only when its key is set (`src/lib/ai/providers.ts`). Never commit keys.
