# Downbot

An authentication-backed, multi-model AI chat app. Users register or log in, then chat
with an AI assistant that streams its replies token-by-token, remembers things about the
user across sessions, can search the web, and automatically titles each conversation.

## Features

- **Auth** — register, login, rotating refresh sessions, protected routes, logout. One
  active refresh session per account; passwords hashed with bcrypt.
- **Chat** — send a message and get a streamed (SSE) response from the AI agent, rendered
  as Markdown (via `react-markdown` + `remark-gfm`) as it arrives.
- **Conversations** — every chat is saved; the sidebar lists past conversations, and each
  one gets an auto-generated title (via a small Groq-backed title model) from its first
  message.
- **Persistent user memory** — the agent has `getUserContext` / `setUserContext` tools it
  can call to remember durable facts about a user (name, preferences, ongoing projects)
  and recall them in later sessions.
- **Web search tool** — the agent is wired to a Tavily MCP server, so it can search the
  web as part of answering a question.
- **Theming** — light/dark themes follow the OS `prefers-color-scheme` setting
  automatically, via semantic CSS tokens.

## Tech stack

**Backend** — Node.js (ESM), Express 5, MongoDB/Mongoose, JWT auth (access + rotating
refresh tokens), bcrypt, express-validator, express-rate-limit. AI orchestration via
LangChain / LangGraph, with:
- Chat model: Cohere (`command-a-plus`, via an OpenAI-compatible endpoint)
- Title-generation model: Groq (`qwen3`)
- Tools: a Tavily MCP server for web search, plus custom memory tools

**Frontend** — React 19, Vite, React Router, Redux Toolkit, Axios, Tailwind CSS 4,
`react-markdown`.

**Testing** — Node's built-in test runner + Supertest + `mongodb-memory-server` on the
backend; Vitest + Testing Library + `axios-mock-adapter` on the frontend.

## Project structure

```text
backend/src/
  routes/ -> controller/ -> DAO/ -> models/
  config/       environment validation and database connection
  middleware/   authentication, validation, centralized error handling
  services/ai/  chat model, title-generation model, memory tools
  validators/   express-validator rules
  utils/        JWT, response envelope helpers, AppError
  types/        shared JSDoc domain/response contracts

frontend/src/
  app/              routing and the Redux store
  features/auth/
    API/            Axios requests, single-flight refresh/retry
    State/          Redux Toolkit auth slice
    Hooks/          form state, validation, session lifecycle
    UI/             pages and presentational components
  features/conversation/
    API/            Axios requests + SSE stream parsing
    State/          Redux Toolkit conversation slice
    Hooks/          send/load conversations, streaming state
    UI/             chat page, sidebar, composer, message thread, markdown rendering
```

Each feature owns the same four layers (API / State / Hooks / UI). UI components never
call Axios or dispatch Redux actions directly — Hooks connect the API and State layers,
and the API layer receives session callbacks rather than importing the store.

## Run locally

Requirements: Node.js **22.22+** and MongoDB.

```sh
npm install
cp backend/.env.example backend/.env
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
# Run the command twice. Put different values in ACCESS_TOKEN_SECRET and
# REFRESH_TOKEN_SECRET in backend/.env.
npm run dev
```

Open **http://127.0.0.1:5173**. The API listens on port **5001**. Keep the same hostname
while testing — switching between `localhost` and `127.0.0.1` changes cookies.

### Environment variables (`backend/.env`)

| Variable               | Required | Purpose                                              |
|-------------------------|:--------:|-------------------------------------------------------|
| `NODE_ENV`              | yes      | `development`, `test`, or `production`                |
| `PORT`                  | no       | API port (default `5001`)                              |
| `MONGODB_URI`           | yes      | MongoDB connection string                              |
| `ACCESS_TOKEN_SECRET`   | yes      | 32+ chars, distinct from the refresh secret            |
| `REFRESH_TOKEN_SECRET`  | yes      | 32+ chars, distinct from the access secret             |
| `GROQ_API_KEY`          | yes      | Powers conversation-title generation                   |
| `COHERE_API_KEY`        | yes      | Powers the main chat model                              |
| `TAVILY_URL`            | yes      | MCP endpoint the agent uses for web search              |

Do not commit `.env`. `backend/.env.example` currently only lists the auth-related
variables — add the three AI-related keys above to your local `.env` as well.

## Validation

```sh
npm run lint
npm test
npm run build
```

Backend tests launch an isolated MongoDB through `mongodb-memory-server` (the first run
may download a MongoDB binary; reuse an installed one with
`MONGOMS_SYSTEM_BINARY="$(command -v mongod)" npm test`). Tests cover the auth lifecycle,
validation, token rotation/replay, route guards, and Axios retry behavior.

## API overview

Base path: `/api/v1`. All responses use a `{ success, message, data | errors }` envelope.

**Auth** (`/auth`) — `POST /register`, `POST /login`, `POST /refresh`, `POST /logout`,
`GET /me`. Full request/response contracts are documented in
[backend/README.md](./backend/README.md).

**Conversation** (`/conversation`), all requiring `Authorization: Bearer <accessToken>`:
- `POST /` — send a message (`content`, optional `conversationId`); streams the AI's
  reply back over Server-Sent Events, creating a new conversation and title if none was
  given.
- `GET /` — list the current user's conversations.
- `GET /messages/:conversationId` — fetch all messages in a conversation.

## Production

`npm run build` creates `frontend/dist`. Serve it with an HTTPS reverse proxy that:

1. Proxies `/api/*` to the Express API, without stripping the `/api` prefix.
2. Serves the Vite output and falls back to `index.html` for frontend routes.
3. Keeps the frontend and API on the same origin (no CORS is used).

Set `NODE_ENV=production`, provide all required environment variables above, and run
`npm start`. Configure Express `trust proxy` for your actual proxy topology so IP-based
rate limiting stays correct.

