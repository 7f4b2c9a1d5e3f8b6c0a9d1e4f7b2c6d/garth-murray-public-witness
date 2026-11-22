# Garth Murray — public witness archive

Static site published at [garth-murray-public-witness.vercel.app](https://garth-murray-public-witness.vercel.app/).

## How to read this archive

- **Publisher:** Garth Murray (Wollongong, NSW). This is a **user-published archive** of pages and saved model outputs he chose to publish.
- **Not vendor proof:** Text attributed to Grok, Gemini, DeepSeek, etc. is **saved conversation output**, not an official transcript or corporate statement from xAI, Google, DeepSeek, or other labs.
- **Not verified:** Claims (including theological, medical, quantum, or materials) are **not independently verified** here unless a page says otherwise with a primary source.
- **Corrections:** Factual/methodology fixes are listed on [corrections.html](/corrections.html) (22 November 2026 review).
- **AI records index:** Per-model saved records live under [ai-records.html](/ai-records.html) and `/records/`.

## Run locally

From this directory:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/` (use `.html` paths; `vercel.json` rewrites apply on Vercel only).

## Deploy

Pushes to `main` on GitHub trigger Vercel production deploy for this repository.