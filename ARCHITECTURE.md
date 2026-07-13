# Signals Architecture

## Overview

Signals is a Rust web application split into a backend API and a WASM frontend.

```
┌─────────────────┐      HTTP / SSE      ┌─────────────────┐
│   Leptos WASM   │ ◄──────────────────► │   Axum Backend  │
│  (frontend/)    │                      │  (backend/)     │
└─────────────────┘                      └────────┬────────┘
                                                  │
                                                  ▼
                                           ┌──────────────┐
                                           │   SQLite     │
                                           │  (signals.db)│
                                           └──────────────┘
```

## Backend (`backend/src/`)

| Module | Responsibility |
|--------|----------------|
| `main.rs` | Bootstrap: tracing, DB, clients, scanner, server |
| `lib.rs` | `build_app_router` — composes all routes and middleware |
| `config.rs` | Env-driven configuration with sensible defaults |
| `db.rs` | SQLite pool + migrations |
| `auth.rs` | API key auth, gateway session, account gating |
| `api.rs` | `/api/v1/*` REST endpoints |
| `agents.rs` / `agents_store.rs` | Agent and mission REST/SSE handlers |
| `alerts.rs` | Keyword alert scanner and alert hits |
| `entities.rs` | Entity / relationship graph |
| `generator.rs` | Synthetic threat/news feed generation |
| `intelligence.rs` | OpenSky flights, VesselAPI shipping, war RSS |
| `news.rs` | FinancialJuice / Google News feed |
| `satellites.rs` | Mock satellite positions |
| `support.rs` | Support chat and feature-builder LLM proxy |
| `workspaces.rs` | Dashboard workspace persistence |

## Frontend (`frontend/src/`)

| Module | Responsibility |
|--------|----------------|
| `main.rs` | Module declarations, mount App |
| `app.rs` | Routing shell |
| `pages/home.rs` | Public marketing site |
| `workspace.rs` | Dashboard workspace shell |
| `workspace_layout.rs` | Panel layout state |
| `workspace_storage.rs` | LocalStorage + backend sync |
| `panels/` | Individual dashboard panels |
| `map_view.rs` | Globe / map bridge to JS |
| `components/` | Reusable UI components |

## Data flow

1. Browser loads static `frontend/dist/` from Axum.
2. WASM mounts and opens `EventSource` to `/api/stream` for live feed.
3. Dashboard panels fetch data from `/api/*` endpoints.
4. Keyword alert scanner runs every 60s, scanning recent threats/news.
5. External API calls are cached (flights 30s, shipping 60s, war news 120s, news RSS 60s).
