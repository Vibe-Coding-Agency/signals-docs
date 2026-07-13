# Signals — Agent Guide

This repo documents **Signals**, the Vibe Coding Agency intelligence platform.

## For AI agents working on Signals

1. **Main code repo**: `https://github.com/Vibe-Coding-Agency/signals`
2. **Read first**:
   - `DESIGN.md` — product and design specification
   - `API_SPEC.md` — API key system draft
   - `docs/superpowers/specs/2026-07-11-signals-feature-roadmap.md` — roadmap
3. **Run before committing**:
   ```bash
   cargo fmt
   cargo clippy --workspace --all-targets
   cargo test --workspace
   cd frontend && trunk build --release
   ```
4. **Architecture**:
   - Backend is Axum + SQLite (`backend/src/`).
   - Frontend is Leptos CSR + WASM (`frontend/src/`).
   - Shared router builder is in `backend/src/lib.rs` (`build_app_router`).
   - Config is env-driven via `backend/src/config.rs`.
5. **Do not commit** `frontend/dist/`, SQLite files, or `.env`.
6. **Worktrees** `.worktrees/ux-overhaul-phase1` and `.worktrees/agent-dispatch` are historical; their content has been merged to `main`.

## Common tasks

- Add a new dashboard panel → see `frontend/src/panels/` and `frontend/src/workspace.rs`.
- Add a new API route → register it in `backend/src/lib.rs`.
- Add a migration → create `backend/migrations/NNN_name.sql` and add it to `backend/src/db.rs`.
- Change external API endpoints → update `backend/src/config.rs`.

## Deployment

```bash
# List Dagger functions
dagger call -m ./ --help

# Common
dagger call -m ./ lint
dagger call -m ./ test
dagger call -m ./ build-backend
dagger call -m ./ build-frontend
dagger call -m ./ build-image
```
