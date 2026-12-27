# Signals

<!-- product-intro-video -->
<a href="https://github.com/Vibe-Coding-Agency/signals-docs/releases/download/intro-video/Vibe-Coding-Agency-signals-docs-intro.mp4?v=3"><img src="https://github.com/Vibe-Coding-Agency/signals-docs/releases/download/intro-video/Vibe-Coding-Agency-signals-docs-preview.gif?v=3" alt="Signals intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/Vibe-Coding-Agency/signals-docs/releases/download/intro-video/Vibe-Coding-Agency-signals-docs-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/Vibe-Coding-Agency/signals-docs/releases/download/intro-video/Vibe-Coding-Agency-signals-docs-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Signals is the Vibe Coding Agency's real-time intelligence dashboard. It combines a cinematic product website with a live dashboard that tracks threats, flights, shipping, war news, satellites, entities, and autonomous agent missions.

## What it does

- **Public site** (`/`): product marketing, pricing, live dashboard preview.
- **Dashboard** (`/app`): dark-themed HUD with a 3D globe / map, threat tracker, world intel panels, and agent dispatch.
- **API** (`/api/v1/*`): API-key-gated REST and SSE endpoints for enterprise customers.
- **Agents** (`/api/agents`, `/api/missions`): create agents, dispatch missions, and stream mission logs.

## Stack

| Layer | Tech |
|-------|------|
| Backend | Rust (Axum, Tokio, SQLx, SQLite) |
| Frontend | Rust (Leptos CSR) + WASM + Three.js / MapLibre |
| 3D / Map | Three.js globe + MapLibre map |
| Build | Cargo workspace, Trunk for frontend |
| CI / Deploy | Dagger Go module, Fly.io |

## Quick start

```bash
# 1. Clone the repo
git clone https://github.com/Vibe-Coding-Agency/signals.git
cd signals

# 2. Copy environment defaults
cp .env.example .env
# Edit .env to add PARSE_API_KEY, VESSEL_API_KEY, and optional LLM keys.

# 3. Build the frontend
cd frontend && trunk build --release && cd ..

# 4. Run the backend
cargo run -p signals-backend

# 5. Open http://localhost:8080
```

## Useful commands

```bash
cargo check --workspace
cargo test --workspace
cargo clippy --workspace --all-targets
cargo fmt
cd frontend && trunk build --release
```

## Links

- Main repo: https://github.com/Vibe-Coding-Agency/signals
- Docs: https://github.com/Vibe-Coding-Agency/signals-docs
