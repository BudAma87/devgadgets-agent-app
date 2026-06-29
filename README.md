# devgadgets-agent-app

> Sample AI agent and web app that consumes the [`devgadgets-mcp-server`](#related-repo) over MCP. A **Next.js** chat UI sits in front of a **FastAPI + LangChain** agent (Azure OpenAI) that auto-discovers the server's tools and answers questions grounded in the mock catalog — including placing mock orders with user confirmation. A learning POC demonstrating the **client** side of MCP and a basic agent tool-calling loop.

**Status:** Planning / pre-development
**Depends on:** [`devgadgets-mcp-server`](#related-repo) reachable at an MCP HTTP URL

---

## Table of contents
1. [Why this repo exists](#1-why-this-repo-exists)
2. [What you'll learn](#2-what-youll-learn)
3. [Assumptions](#3-assumptions)
4. [Tech stack](#4-tech-stack)
5. [Architecture](#5-architecture)
6. [Key workflow](#6-key-workflow)
7. [API surface](#7-api-surface)
8. [Agent design](#8-agent-design)
9. [Project structure](#9-project-structure)
10. [Build plan — three phases](#10-build-plan--three-phases)
11. [Environment variables](#11-environment-variables)
12. [Definition of done](#12-definition-of-done)
13. [Next steps after the POC](#13-next-steps-after-the-poc)

---

## 1. Why this repo exists

A sample web app with a chat box. Behind it, an AI agent connects to `devgadgets-mcp-server` over HTTP, discovers its tools automatically, and uses them to answer questions like *"What keyboards do you have under $150, and are any in stock?"* — then can place a mock order on request. This teaches the **client** half of MCP and how a simple agent loop works.

## 2. What you'll learn

- How an **MCP client** connects to a server and auto-discovers tools (no hardcoded schemas)
- How an **agent loop** works: model → pick tool → call MCP → feed result back → answer
- How to expose an agent through a clean **web UI** with streaming responses
- How to wire two repos together (agent ⇄ MCP server) locally and in the cloud
- Where human-in-the-loop confirmation belongs (the `place_order` write tool)

## 3. Assumptions

- This repo depends on `devgadgets-mcp-server` being reachable: local `http://localhost:3000/mcp` in dev, the Azure URL in prod.
- LLM is **Azure OpenAI**; Anthropic or OpenAI direct are drop-in alternatives.
- No real user accounts in the POC; a single shared chat session is fine.
- Same cloud target as the server — **Azure Container Apps**.

## 4. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js (TypeScript), App Router | Default for public-facing apps; easy streaming chat UI |
| Agent backend | Python FastAPI | Default for AI services; pairs with LangChain |
| Orchestration | LangChain + **MCP adapter** | Native MCP tool loading; standard tool-calling agent |
| LLM | Azure OpenAI (GPT-4o / 4.1) | Default LLM |
| MCP transport | Streamable HTTP | Matches the server's cloud transport |
| Container / host | Docker → Azure Container Apps | Consistent with the server repo |
| CI/CD | GitHub Actions | Build + test both services |

> **Alternative path:** a .NET-native version using **Semantic Kernel** (agent) + **Blazor** (UI) is equally valid if you prefer an all-.NET stack.

## 5. Architecture

Three moving parts: the browser chat (Next.js), the agent API (FastAPI), and the MCP server (other repo). The agent is just an MCP *client* pointed at the server.

```mermaid
flowchart LR
  U[User in browser] --> FE[Next.js chat UI]
  FE -- POST /chat --> AG[FastAPI agent service]

  subgraph Agent["Agent service (LangChain + Azure OpenAI)"]
    AG --> LLM[(Azure OpenAI)]
    AG -- MCP client (HTTP) --> MCP
  end

  subgraph Server["devgadgets-mcp-server"]
    MCP[Tools + resources] --> DATA[(mock_data.json)]
  end
```

## 6. Key workflow

```mermaid
sequenceDiagram
  participant U as User
  participant FE as Next.js UI
  participant AG as FastAPI agent
  participant LLM as Azure OpenAI
  participant MCP as devgadgets-mcp-server

  U->>FE: "Any keyboards under $150 in stock?"
  FE->>AG: POST /chat {message}
  AG->>MCP: tools/list (on startup, cached)
  AG->>LLM: prompt + available MCP tools
  LLM-->>AG: call search_products("keyboard")
  AG->>MCP: search_products(...)
  MCP-->>AG: matching products (mock data)
  AG->>LLM: tool result
  LLM-->>AG: final grounded answer
  AG-->>FE: stream answer
  U->>FE: "Order the Aurora keyboard"
  AG->>LLM: intent → place_order (write tool)
  Note over AG,FE: surface confirmation to user before calling
  AG->>MCP: place_order(P-1001)
  MCP-->>AG: {order_id: "O-5567"}
  AG-->>FE: "Order O-5567 placed."
```

## 7. API surface

| Method / route | Purpose | Auth |
|---|---|---|
| `POST /chat` | Send a user message, stream agent response | none (POC) |
| `GET /tools` | Debug: list MCP tools the agent discovered | none (POC) |
| `GET /health` | Liveness for Container Apps | none |

## 8. Agent design

- **Model:** Azure OpenAI chat model with tool calling enabled.
- **Tool source:** load tools dynamically from the MCP server via the LangChain MCP adapter at startup — never hardcode schemas. New tools on the server appear automatically.
- **Loop:** standard tool-calling agent — model proposes a tool call → agent executes it against the MCP server → result returned to the model → repeat until a final answer.
- **Human-in-the-loop:** `place_order` (write) requires explicit user confirmation in the UI before execution. Read tools run freely.
- **Grounding:** also expose `catalog://overview` as context so the model knows the store's scope.
- **Guardrails (POC level):** cap tool-call iterations per message; basic input length limit; keep Azure OpenAI keys in env / Key Vault, never in the frontend.

## 9. Project structure

```
devgadgets-agent-app/
├── agent/                      # Python FastAPI + LangChain agent service
│   ├── app/
│   │   ├── main.py             # FastAPI app: /chat /tools /health
│   │   ├── agent.py            # LangChain agent + MCP tool loading
│   │   ├── mcp_client.py       # connects to devgadgets-mcp-server over HTTP
│   │   └── config.py           # env: AZURE_OPENAI_*, MCP_SERVER_URL
│   ├── tests/
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── .env.example
├── web/                        # Next.js (TypeScript) chat UI
│   ├── src/app/
│   │   └── page.tsx            # the chat screen
│   ├── src/components/         # ChatBox, MessageList, ConfirmDialog
│   ├── src/lib/api.ts          # calls the agent /chat endpoint
│   ├── Dockerfile
│   ├── package.json
│   └── .env.example            # NEXT_PUBLIC_AGENT_URL
├── docker-compose.yml          # runs web + agent + (optionally) the server
├── .github/workflows/ci.yml
└── README.md
```

## 10. Build plan — three phases

### Phase 1 — Local, agent only (riskiest slice first)
1. Run `devgadgets-mcp-server` locally in HTTP mode (`http://localhost:3000/mcp`).
2. Build the FastAPI agent: connect via the MCP adapter, hit `GET /tools`, confirm the server's tools show up.
3. Hit `POST /chat` from curl/Postman and verify the agent calls `search_products` and answers from mock data. **No UI yet** — prove the loop works first.

### Phase 2 — Add the web app
1. Build the Next.js chat screen calling `POST /chat` with streaming.
2. Add a confirmation dialog for the `place_order` write action.
3. Run everything with one `docker-compose up` (web + agent + server).

### Phase 3 — Cloud
1. Containerize and deploy both `agent` and `web` to **Azure Container Apps** via GitHub Actions.
2. Point the agent's `MCP_SERVER_URL` at the server's deployed Azure URL.
3. Store Azure OpenAI keys in Container Apps secrets / Key Vault.
4. Smoke-test the public web app end to end.

## 11. Environment variables

**agent/.env**
```
AZURE_OPENAI_ENDPOINT=https://<your>.openai.azure.com/
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_DEPLOYMENT=gpt-4o
MCP_SERVER_URL=http://localhost:3000/mcp   # prod: the Azure URL of the server
```

**web/.env**
```
NEXT_PUBLIC_AGENT_URL=http://localhost:8000  # prod: the Azure URL of the agent
```

## 12. Definition of done

- [ ] Agent auto-discovers the server's tools (visible at `GET /tools`)
- [ ] `POST /chat` returns grounded answers using mock catalog data
- [ ] Web chat UI streams responses
- [ ] `place_order` asks for confirmation in the UI before executing
- [ ] Whole thing runs with one `docker-compose up`
- [ ] Both services deployed to Azure, talking to the server's cloud URL

## 13. Next steps after the POC

1. Add chat history/sessions (Redis) so conversations persist.
2. Add a second MCP server and watch the agent juggle tools from both.
3. Add auth (Entra External ID) before any public exposure.
4. Try a .NET variant with **Semantic Kernel** to compare against the Python/LangChain version.

---

## Related repo

**[`devgadgets-mcp-server`](.)** — the sample MCP server this app talks to. Build it through Phase 1 first, then start this app's Phase 1 pointed at the local `http://localhost:3000/mcp`.
