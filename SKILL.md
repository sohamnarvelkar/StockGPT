---
name: stockgpt-financial-terminal
description: Run, maintain, and extend StockGPT — an AI equity and market intelligence terminal built with React 19, TypeScript, Vite 6, Recharts, and Google Gemini (`@google/genai`). Use when setting up the app, diagnosing API/quota or Vite dev server issues, or generating structured equity analysis matching the `StockGPTResponse` schema.
version: "1.0"
---

# StockGPT — AI Financial Intelligence Terminal

StockGPT is a client-side equity and market analysis web application powered by **Google Gemini (`gemini-2.5-flash`)**, **Google Search Grounding** (with automatic fallback when grounding quota is exceeded), **React 19**, **Vite 6**, and **Recharts 3**.

## Project Architecture

| Path | Purpose |
| :--- | :--- |
| [App.tsx](App.tsx) | Main terminal UI, search input, navbar controls, alerts, and analysis views |
| [services/geminiService.ts](services/geminiService.ts) | `analyzeStock`, `getApiKey`, `StockGPTError`, data repair, schema validation, and grounding fallback |
| [types.ts](types.ts) | TypeScript interfaces (`StockGPTResponse`, `PredictionScenario`, `SignalData`, `KeyMetrics`, `PriceAlert`) |
| [vite.config.ts](vite.config.ts) | Injects `GEMINI_API_KEY`, `GEMINI_MODEL`, and optional Firebase env vars at build/dev time |
| [components/modals/ApiKeyModal.tsx](components/modals/ApiKeyModal.tsx) | In-browser API key setup persisted in `localStorage` (`custom_gemini_api_key`) |
| [components/charts/](components/charts/) | Recharts visualizations (forecast trajectory, scenario bars, portfolio pie, sentiment gauge, history table) |
| [context/AuthContext.tsx](context/AuthContext.tsx) | Local mock authentication and subscription tier state (`localStorage`) |
| [context/AlertContext.tsx](context/AlertContext.tsx) | Price alert monitors (`stockgpt_alerts` in `localStorage`) with browser notifications |

## Setup & Running Locally

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure Gemini API Key**
   Choose one of:
   - **Environment file:** Add `GEMINI_API_KEY=your_key` (and optionally `GEMINI_MODEL=gemini-2.5-flash`) to `.env.local`. Restart Vite after editing `.env.local` because `vite.config.ts` injects env variables at startup.
   - **In-Browser UI:** Click the **Key** icon in the top-right navbar to save a key in `localStorage` via `ApiKeyModal`.

3. **Start the dev server**
   ```bash
   npm run dev
   ```
   Vite serves on `http://localhost:5173` by default (or the next free port such as `5174` if `5173` is in use).

4. **Production build**
   ```bash
   npm run build
   ```

## Analysis Workflow (`analyzeStock`)

When analyzing a ticker or company query (e.g., `AAPL`, `RELIANCE.NS`, `NVDA`):

1. **API Key Resolution (`getApiKey`)**: Reads `process.env.API_KEY` (injected by `vite.config.ts`), `import.meta.env`, or `localStorage.getItem('custom_gemini_api_key')`.
2. **Primary Call (With Search Grounding)**: Calls `ai.models.generateContent` on `gemini-2.5-flash` with `tools: [{ googleSearch: {} }]` and `thinkingConfig: { thinkingBudget: 2048 }`.
3. **Quota Fallback**: If Google Search Grounding returns a quota/rate-limit error (`429` / `RESOURCE_EXHAUSTED`), `runWithModel` automatically retries on the same model without `tools` and with `responseMimeType: 'application/json'`.
4. **Repair & Validation**: Strips markdown code fences, parses JSON, runs `repairData` to normalize missing arrays/fields, and validates required fields (`symbol`, `summary`, `signal`, `sections`/`scenarios`) via `validateSchema`.

## Output Schema (`StockGPTResponse`)

- `type`: `"single"`
- `symbol`, `companyName`, `currentPrice` (number), `currency`, `summary`
- `sections`: Markdown sections (`Fundamentals`, `Technicals`, `Global Market & Macro Analysis`, `Risks`)
- `scenarios` & `forecasts`: Bull, Base, and Bear targets across `1M`, `6M`, and `12M`
- `signal`: `BUY` / `SELL` / `HOLD` with `confidenceScore` (0–100) and `rationale`
- `metrics`: `peRatio`, `marketCap`, `epsGrowth`, `profitMargin`, `roe`, `rsi`, `shortTermTrend`
- `portfolioAllocation`, `recommendations` (peer comparison), and `news`

## Troubleshooting

- **`429 RESOURCE_EXHAUSTED` / Quota exceeded**: Free-tier or restricted API keys often have zero quota for Google Search Grounding. `services/geminiService.ts` falls back to ungrounded JSON generation automatically; if standard generation also hits rate limits, wait a minute or check usage at `ai.dev/rate-limit`.
- **Env changes not taking effect**: Restart `npm run dev` after modifying `.env.local`.
- **Never commit secrets**: Keep `.env.local` out of version control (`.gitignore` already excludes `.env.local` and `*.local`).
