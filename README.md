# Relay

An AI chat application built around three backend problems that simple chatbots ignore: **context management**, **conversation state handling** and **scalable request processing**. A React workspace shows all three working live.

![Relay chat workspace](docs/screenshot.png)

## Highlights

- **Asynchronous by design.** The API never calls the AI provider. It saves the message, enqueues a job and returns `202`. Workers stream the reply back over Server-Sent Events.
- **Correct under concurrency.** One atomic database update claims the conversation, so a double-click or a second tab gets `409` instead of corrupting message order.
- **Bounded context.** Each reply sends the newest messages that fit a token budget, plus a running model-written summary of older ones. Nothing the user said is silently dropped.
- **Provider-agnostic.** Anthropic, OpenAI (or any OpenAI-compatible API) and an offline demo model sit behind one `stream()` interface.
- **Built to fail gracefully.** Retries before the first token, offset-based stream resync, cancel, graceful worker drain and stale-state recovery.
- **Visible internals.** A state rail and a context meter show queueing, state and token usage in the UI.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite, react-markdown |
| API | Node.js, Express, Zod |
| Data | MongoDB (Mongoose) |
| Queue and events | Redis, BullMQ, pub/sub, SSE |
| Deployment | Docker Compose, nginx |

## Quick start

Only Node.js 18+ is needed. No Docker, MongoDB or Redis.

```bash
npm run dev
```

Open http://localhost:5173. This is lite mode: data is saved to `server/data/relay-data.json` and jobs run inside the API process. The default `AI_PROVIDER=mock` is a built-in demo model, so no API key is required.

Use a real model:

```bash
AI_PROVIDER=anthropic ANTHROPIC_API_KEY=sk-ant-... npm run dev
# or
AI_PROVIDER=openai OPENAI_API_KEY=sk-... npm run dev
```

### Full stack with Docker

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:8080. Scale workers with `docker compose up --build --scale worker=3`.

### Things to try

1. Send `My name is Priya. Remember it.`, then `What is my name?`.
2. Set `CONTEXT_TOKEN_BUDGET=600`, chat for a few turns and watch older messages collapse into a summary in the Context panel.
3. Press **Stop** during a reply to cancel generation.

## Architecture

```
Browser (React) ──POST /messages──▶ API (Express) ──claim + save──▶ MongoDB
      ▲                                  │ enqueue
      │ SSE                              ▼
      └──────── API ◀── pub/sub ──── Redis (BullMQ) ──job──▶ Worker × N ──stream──▶ AI provider
```

**Request flow**

1. `POST /api/conversations/:id/messages` is rate-limited per browser.
2. The conversation is claimed atomically (`idle` or `error` becomes `queued`). A second message while busy returns `409`.
3. The user message and an empty assistant message are stored with sequence numbers, and a job is enqueued.
4. A worker sets `processing`, builds the context window and streams the reply. State becomes `streaming` on the first token.
5. Each token is published to Redis with its offset. Every API instance forwards events to its SSE connections.
6. The final text is saved and the state returns to `idle`.

**Conversation states:** `idle` → `queued` → `processing` → `streaming` → `idle`, with `error` on provider failure. A busy state older than 2 minutes is treated as stale, so a crashed worker cannot lock a chat.

## Context management

Messages are chosen newest first until the budget is spent:

```
available = max(budget - summaryTokens - systemTokens, 200)
```

Messages that no longer fit are merged into the conversation summary by a model call, and `summarizedUpTo` records how far the summary reaches. If summarising fails, a crude extract is used so a reply is never blocked. Token counts are estimated (about 4 characters per token); swap `estimateTokens` for your provider's tokenizer for exact counts.

## API

All routes need an `x-client-id` header.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Provider, model, budget, worker count |
| GET, POST | `/api/conversations` | List and create |
| GET, PATCH, DELETE | `/api/conversations/:id` | Read, rename, delete |
| POST | `/api/conversations/:id/messages` | Send (`202`, `409` if busy, `429` if rate-limited) |
| POST | `/api/conversations/:id/stop` | Stop the current reply |
| GET | `/api/conversations/:id/context` | Context window stats |
| GET | `/api/conversations/:id/events` | SSE: `state`, `token`, `context`, `done`, `error` |

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `AI_PROVIDER` | `mock` | `mock`, `anthropic` or `openai` |
| `CONTEXT_TOKEN_BUDGET` | `3000` | History tokens sent per reply |
| `WORKER_CONCURRENCY` | `5` | Replies processed at once per worker |
| `RATE_LIMIT_PER_MIN` | `30` | Messages per minute per browser |
| `MAX_OUTPUT_TOKENS` | `1024` | Reply length cap |
| `LITE_MODE` | `true` locally | In-memory store and in-process queue |

## Adding a provider

Create `server/src/services/ai/yourprovider.js` returning `{ name, model, stream({ system, messages, maxTokens, signal, onToken }) }`, call `await onToken(text)` for each chunk, return `{ text }`, then register it in `services/ai/index.js`.

## Testing

```bash
npm test
```

Runs the unit tests for the context-window logic (6 tests).

## Project structure

```
server/src/
  index.js, worker.js, workerRuntime.js, queue.js, config.js
  routes/conversations.js
  models/              Conversation, Message
  lite/                JSON-file store, in-process queue and pub/sub
  middleware/          client id, Redis rate limiter
  services/            reply, context, contextWindow, state, events, ai/
client/src/
  hooks/useChat.js     state, SSE handling, resync
  components/          Sidebar, MessageList, MessageBubble, Composer, StateRail, ContextPanel
```

## Known limitations and roadmap

- Anonymous per-browser client id; replace with JWT or sessions in `middleware/client.js`.
- Fixed-window rate limiter; a sliding window would remove boundary bursts.
- Pub/sub is at-most-once; offset resync covers gaps today, Redis Streams would allow replay.
- No integration or end-to-end tests yet.
- Planned: tool use, file attachments, usage metering, structured logging and metrics.
