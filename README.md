# MicroApps

A growing collection of small developer tools in one place: formatters, converters, calculators, PDF tools and local AI helpers. No sign-up.

**Live demo:** https://microapps.techbuilder.in

## Status

183 tools are listed in the app, in 11 categories. They are at different stages:

| Stage | Tools |
|---|---|
| Working in the browser | 54 |
| Working with local AI (needs [Ollama](https://ollama.com)) | 17 |
| Need the app's server | 10, see [Known issues](#known-issues) |
| Preview only, marked "Coming soon" | 102 |

## What works

- **Developer:** JSON Formatter, Base64, Regex Tester, UUID Generator, JWT Decoder, HTML ↔ Markdown, Code Beautifier
- **Data and conversion:** units, dates, age, percentages, number bases, colors, Roman numerals, loan/EMI, compound interest, discounts, data rates, speed, numbers to words, aspect ratio, currency
- **PDF:** text extraction, merge, split, extract/delete/rotate pages, watermark, page numbers, remove metadata
- **File:** Base64 ↔ image, image to text (OCR), file sizes, JSON ↔ CSV
- **Data processing:** JSON queries, CSV analyzer, log parser, filter and sort
- **Productivity and automation:** Git diff viewer, code minifier, env variable manager, API mock generator, data mapper, cron simulator
- **Security:** password strength, encryption/decryption, JWT generator and validator, XSS payload tester
- **Network and geo:** status codes, speed test, DNS lookup, HTTP headers, distance, map coordinates, geolocation
- **AI (Ollama):** text summarizer, grammar fixer, error and stack trace explainer, log analyzer, README generator, image description, model comparator, JSON insights, and eight PDF tools such as summary, key points and resume parser
- **AI app generator:** describe a small tool and get a working React component (Ollama, or your own API key for a cloud model)

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4, Radix UI, lucide icons, light and dark theme
- Prisma with SQLite, for apps made with the AI generator
- pdf-lib and pdf-parse, tesseract.js, papaparse, jose, jmespath

## Run it locally

Needs Node.js 20 or newer.

```bash
npm install
echo 'DATABASE_URL="file:./dev.db"' > .env
npx prisma migrate deploy
npx prisma generate
npm run dev
```

Open http://localhost:3000.

For the AI tools, start Ollama (`ollama serve`) and pull the model that the tool shows. The app expects it at `http://localhost:11434`.

### Environment variables

| Name | Needed for |
|---|---|
| `DATABASE_URL` | Prisma, always required |
| `OPENWEATHERMAP_API_KEY` | Weather tool |
| `IPINFO_TOKEN` | Geolocation, optional (higher limits) |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | AI app generator with a cloud model, optional |

## Project structure

```
src/registry/registry.ts   list of all tools: title, category, tags, how each one runs
src/micro-apps/<slug>/     one folder per tool
src/app/apps/[slug]/       page that loads a tool
src/app/api/               server routes: network tools, PDF text, AI, saved apps
src/app/builder, custom/   workflow builder and AI app generator
prisma/                    database schema and migrations
```

**Add a tool:** create `src/micro-apps/<slug>/index.tsx` with a default-exported component, then add one entry to `registry.ts`.

## Hosting it publicly

Some routes in `src/app/api/proxy/` open any address a visitor types in, and others use the server's Ollama. On a public server, block them or limit where they can connect.

The live demo runs in Docker without internet access for the app, behind nginx. Tools that run in the browser work there, and so do PDF text extraction, currency and geolocation. AI tools, the other network tools and saving apps are switched off.

## Known issues

- `npm run build` stops on a type error in `src/micro-apps/ai-pdf-extract-tables/index.tsx`: with React 19, `JSX.Element` has to be `React.JSX.Element`. `npm run dev` is not affected.
- API Tester, GraphQL Tester, CORS Tester and Webhook Trigger send a `GET` request, but their server routes only accept `POST`, so they don't work yet.
- IP Lookup calls ip-api.com over HTTPS, which its free plan does not offer.
