# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PanSou is a high-performance cloud storage resource search API written in Go, with an MCP (Model Context Protocol) server in TypeScript. It aggregates search results from Telegram channels and 78+ web scraping plugins, returning unified results for cloud storage links (Baidu, Aliyun, Quark, 115, PikPak, etc.) and magnet/ED2K links.

## Build & Run Commands

### Go Backend
```bash
# Build (native)
go build -o pansou .

# Build (Linux release)
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w -extldflags '-static'" -o pansou .

# Run
./pansou

# Run with minimal config
PORT=8888 ENABLED_PLUGINS=labi,zhizhen ./pansou
```

### TypeScript MCP Server
```bash
cd typescript
pnpm install
pnpm build        # compile TypeScript
pnpm start        # run compiled server
pnpm dev          # run with ts-node
pnpm lint         # eslint
pnpm lint:fix     # eslint --fix
```

### Docker
```bash
# CI builds multi-platform images (linux/amd64, linux/arm64)
# Images pushed to ghcr.io on main branch pushes
docker run -d --name pansou -p 8888:8888 ghcr.io/fish2018/pansou:latest
```

There are no Go tests in this project currently.

## Architecture

### Layered Structure
```
main.go → config.Init() → plugin.InitAsyncPluginSystem() → server start

Request flow:
  HTTP Request → api/ (Gin router + middleware) → service/search_service.go → plugin system + TG channels → 2-level cache → response
```

### Key Packages
- **`api/`** — Gin HTTP handlers, router, auth middleware, CORS. Routes are under `/api/` prefix.
- **`service/`** — Core search orchestration. `search_service.go` is the largest file (~45KB), coordinating plugin calls, TG channel searches, result merging/dedup/sorting, and caching.
- **`model/`** — Request/response data structures and `SearchResult` type.
- **`config/`** — All configuration via environment variables. `config.go` parses dozens of env vars into `AppConfig` struct.
- **`plugin/`** — Plugin system. `plugin.go` defines interfaces and the plugin manager. Each subdirectory is one plugin.
- **`util/`** — HTTP client, HTML/regex parsing, compression, JWT, worker pool (`util/pool/`), and the 2-level cache system (`util/cache/`).
- **`typescript/`** — MCP server that wraps the Go API for Claude Desktop integration.

### Plugin System
Plugins auto-register via `init()` functions and blank imports in `main.go`. To add a new plugin:
1. Create `plugin/<name>/<name>.go` implementing `AsyncSearchPlugin` interface
2. Add blank import `_ "pansou/plugin/<name>"` in `main.go`
3. Enable via `ENABLED_PLUGINS=<name>` env var (plugins must be explicitly listed)

Key interfaces in `plugin/plugin.go`:
- `AsyncSearchPlugin` — Required: `Name()`, `Priority()`, `Search()`, `AsyncSearch()`
- `PluginWithWebHandler` — Optional: registers custom Gin routes
- `InitializablePlugin` — Optional: lazy initialization on first use

### Caching
Two-level cache (memory + disk) in `util/cache/`:
- Sharded memory cache for fast access
- Sharded disk cache with GOB serialization
- `DelayedBatchWriteManager` for optimized disk writes
- Configurable via `CACHE_ENABLED`, `CACHE_PATH`, `CACHE_MAX_SIZE`, `CACHE_TTL` env vars

### API Endpoints
- `GET/POST /api/search` — Main search (params: `keyword`, optional `channels`, `page_token`)
- `POST /api/auth/login` — JWT login (when `AUTH_ENABLED=true`)
- `POST /api/auth/verify` — Token verification
- `POST /api/auth/logout` — Logout
- `GET /api/health` — Health check with plugin/channel info

### Key Environment Variables
- `PORT` (default 8888), `CHANNELS`, `ENABLED_PLUGINS`
- `CACHE_ENABLED`, `CACHE_PATH`, `CACHE_MAX_SIZE`, `CACHE_TTL`
- `ASYNC_PLUGIN_ENABLED`, `ASYNC_RESPONSE_TIMEOUT` (default 4s)
- `AUTH_ENABLED`, `AUTH_USERS`, `AUTH_JWT_SECRET`
- `PROXY`, `HTTP_PROXY`, `HTTPS_PROXY`
- `CONCURRENCY`, `GC_PERCENT`

## Code Conventions

- All code comments, log messages, and git commits are in **Chinese**.
- Go module path is `pansou` (not a full domain path).
- Uses `github.com/bytedance/sonic` for fast JSON (not `encoding/json`).
- HTML scraping uses `goquery`; heavy regex patterns in `util/regex_util.go` and `util/parser_util.go`.
- Detailed design docs in `docs/系统开发设计文档.md` and plugin guide in `docs/插件开发指南.md`.
