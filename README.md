# Voyage: AI Travel-Planning Agent on Cloudflare Workers

Voyage turns one plain-language trip request ("goa jaana hai 5 din ke liye, budget 50k, 4 log") into a structured, editable day-by-day itinerary with a budget breakdown, and remembers each user's past trips. It runs entirely on Cloudflare's developer platform: one Worker, Workers AI, Durable Objects, Vectorize, KV, and static assets.

Built with Claude Code.

---

## Built on Cloudflare

Every layer of the app is a Cloudflare product, wired together through bindings in `wrangler.toml`.

| Cloudflare product | Binding | What Voyage uses it for |
|---|---|---|
| **Workers** | `src/worker.js` | API routing and the main planning pipeline, streamed to the browser over Server-Sent Events |
| **Workers AI** | `AI` | Intent parsing (`@cf/meta/llama-3.1-8b-instruct`), itinerary generation and edits (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`), trip embeddings (`@cf/baai/bge-base-en-v1.5`) |
| **Durable Objects (SQLite)** | `VOYAGE_USER` | One object per user holding their profile, saved trips, and current state |
| **Vectorize** | `VECTORIZE` (`voyage-trips`) | Semantic memory: finds a user's similar past trips so new plans can reuse what they liked |
| **Workers KV** | `VOYAGE_CACHE` | Caches destination data and holds pending trips between voice-tool calls |
| **Static Assets** | `public/` | Serves the chat UI from the same Worker |
| **Browser Rendering** | `BROWSER` | Live destination scraping (written in `src/scraper.js`, disabled in the tested build) |

---

## Architecture

```mermaid
flowchart LR
    U[Browser chat UI<br/>public/index.html] -->|POST /api/chat| W[Worker<br/>src/worker.js]
    W -->|SSE: progress, context_update,<br/>message, itinerary| U
    W --> I[Intent parser<br/>Workers AI Llama 3.1 8B<br/>+ regex fallback]
    W --> DO[(Durable Object<br/>VoyageUser, SQLite)]
    W --> V[(Vectorize<br/>voyage-trips)]
    W --> KV[(Workers KV<br/>VOYAGE_CACHE)]
    W --> S[Scraper<br/>Browser Rendering]
    W --> G[Itinerary generator<br/>Workers AI Llama 3.3 70B<br/>+ template fallback]
    V -. embeddings .- E[Workers AI<br/>bge-base-en-v1.5]
```

### How one request flows

`POST /api/chat` runs a single pipeline and streams each step back to the UI:

1. **Intent.** Parse the message into a trip context: destination, origin, days, travellers, budget, purpose, or an edit, cancel, greeting, or day-navigation intent.
2. **Profile.** Load the user's Durable Object for saved preferences and an origin hint.
3. **Context check.** If anything essential is missing, ask one targeted follow-up question instead of guessing.
4. **Memory.** Embed the request and query Vectorize for the user's similar past trips.
5. **Destination data.** Pull cached destination data from KV (live scraping when enabled).
6. **Generate.** Build a JSON itinerary: per-day plans, flights, hotels, activities, and a budget split that always adds back up to the total.
7. **Save.** Store the trip in the Durable Object and index it in Vectorize for next time.

Follow-ups work against the saved trip: "show me day 2", "actually make it 7 days", "switch destination to Kyoto", "never mind, cancel this".

### API

| Route | Method | Purpose |
|---|---|---|
| `/api/chat` | POST | Main conversational pipeline (SSE stream) |
| `/api/trips` | GET | List a user's saved trips |
| `/api/trip/:id` | GET | Fetch one saved trip |
| `/api/elevenlabs/setup` | POST | Register the voice agent's tools (voice layer, not yet activated) |
| `/api/elevenlabs/generate` | POST | Webhook the voice agent calls to generate a trip (voice layer, not yet activated) |

---

## Scoping decisions

- **Text before voice.** The conversational pipeline was built and tested in text first. The ElevenLabs voice agent endpoints are scaffolded but were never switched on, so the core flow could be proven without a voice layer on top.
- **Deliberately out of scope:** login, payments, and a mobile layout. Users are identified by a client-side ID so the planning flow could ship first.
- **Always degrade, never fail.** Every Workers AI call has a deterministic fallback (a regex intent parser and a template itinerary), so the app keeps answering when the model is unavailable.
- **Built for how people actually type.** The parser handles Hinglish ("mumbai se goa jaana hai"), Indian budget formats ("1.5L", "50k", "2 lakhs"), slang, and mid-conversation corrections.

---

## Testing

`test.js` runs scripted multi-turn sessions against the deployed API. Results are in [`TESTING_REPORT.md`](TESTING_REPORT.md).

- **25 simulated sessions** across personas: business traveller, family, students, retiree couple, honeymooners, Hinglish speakers.
- **97% pass rate** (34 of 35 assertions) on the final run.
- **13 bugs found and fixed** along the way, each logged with root cause and fix.

**Caveat, stated plainly:** during testing the Workers AI free tier (10,000 neurons/day) ran out, so every tested session ran through the fallback parser and template itineraries. The tests validate the pipeline, intent fallback, context collection, and edit flows, not AI-generated itinerary quality.

---

## Current status

| Area | Status |
|---|---|
| Conversational pipeline, context collection, edits, day navigation | Working |
| Durable Object persistence and Vectorize trip memory | Working |
| Regex intent fallback and template itineraries | Working |
| AI intent parsing and AI itineraries | Implemented; needs a Workers Paid plan to run at volume |
| Live destination scraping (Browser Rendering) | Implemented, disabled |
| Voice (ElevenLabs agent) | Scaffolded, not activated |

The public deployment is offline. Run it yourself with the steps below.

---

## Run it yourself

Requires Node.js and a Cloudflare account.

```bash
npm install
cp wrangler.toml.example wrangler.toml

# Create the KV namespace and paste the returned id into wrangler.toml
npx wrangler kv namespace create VOYAGE_CACHE

# Create the Vectorize index (bge-base-en-v1.5 produces 768-dimension vectors)
npx wrangler vectorize create voyage-trips --dimensions=768 --metric=cosine

# Optional, for the voice layer
npx wrangler secret put ELEVENLABS_API_KEY
npx wrangler secret put ELEVENLABS_AGENT_ID

npm run dev      # local development
npm run deploy   # deploy to Cloudflare
```

`scripts/offline.sh` swaps in a maintenance page and redeploys; `scripts/online.sh` restores the app.

---

## Project structure

```
src/
  worker.js       Worker entry point, API routes, planning pipeline, SSE streaming
  intent.js       Workers AI intent parsing + regex fallback (Hinglish, INR budgets)
  itinerary.js    Itinerary generation and edits, with template fallback
  vectorize.js    Trip embeddings and similar-trip search
  VoyageUser.js   Durable Object: per-user profile and trips
  scraper.js      Browser Rendering destination scraper (disabled)
public/
  index.html      Chat UI with itinerary cards
  offline.html    Maintenance page
test.js           Scripted multi-session test runner
TESTING_REPORT.md Results, bugs fixed, and known limitations
```
