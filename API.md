# Signals API Quick Reference

Base URL: `https://signals.vibecodingagency.com`

## Public

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Product website |
| `GET` | `/app` | Dashboard SPA |
| `GET` | `/health` | Health check |
| `GET` | `/health/ready` | Readiness check |

## API key authentication (`Authorization: Bearer sig_...`)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/signals` | List signals |
| `GET` | `/api/v1/signals/:id` | Get signal by ID |
| `GET` | `/api/v1/sources` | List sources |
| `GET` | `/api/v1/briefings` | List briefings |
| `GET` | `/api/v1/briefings/:id` | Get briefing by ID |
| `GET` | `/api/v1/stream` | SSE realtime feed |

## Gateway session (dashboard)

These require headers forwarded by the Agency gateway:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/settings/api-keys` | List API keys |
| `POST` | `/api/settings/api-keys` | Create API key |
| `DELETE` | `/api/settings/api-keys/:id` | Revoke API key |

## Dashboard / public API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/stream` | Public SSE threat/oracle stream |
| `GET` | `/api/news/financialjuice` | FinancialJuice news |
| `GET` | `/api/intelligence/flights` | OpenSky flights |
| `GET` | `/api/intelligence/war` | War feed |
| `GET` | `/api/intelligence/shipping` | VesselAPI / synthetic shipping |
| `GET` | `/api/intelligence/alert-hits` | Keyword alert hits |
| `GET` | `/api/satellites` | Satellite positions |
| `GET` | `/api/entities` | Entity graph |
| `POST` | `/api/entities` | Create entity |
| `GET` | `/api/relationships` | Relationships |
| `GET/POST` | `/api/support` | Support chat |
| `GET` | `/api/support/config` | Support config |
| `POST` | `/api/support/build-feature` | Feature builder |

## Agents

| Method | Path | Description |
|--------|------|-------------|
| `GET/POST` | `/api/agents` | List / create agents |
| `GET` | `/api/agents/:id` | Agent state |
| `POST` | `/api/agents/:id/dispatch` | Dispatch mission |
| `POST` | `/api/agents/:id/chat` | Chat with agent |
| `GET` | `/api/missions/:id/stream` | SSE mission events |

## Workspaces

| Method | Path | Description |
|--------|------|-------------|
| `GET/POST` | `/api/workspaces` | List / create workspaces |
| `GET/PUT/DELETE` | `/api/workspaces/:id` | Workspace CRUD |
| `POST` | `/api/workspaces/:id/set-default` | Set default workspace |
