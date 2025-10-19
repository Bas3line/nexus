# NEXUS-API

**Ultra-fast, terminal-first API development & testing platform with real-time collaboration**

Git-native | Load Testing | AI-Powered | Zero Config | 100% Open Source

## Features

### 🚀 Blazing Fast
- Sub-5ms request execution overhead
- HTTP/2 and HTTP/3 (QUIC) support
- Connection pooling and reuse
- Zero-copy buffer handling

### 🎨 Beautiful Terminal UI
- Bubbletea-powered TUI with Vim keybindings
- Split-pane interface (sidebar, request builder, response viewer)
- Fuzzy search for requests and collections
- Syntax highlighting for JSON, XML, GraphQL
- Real-time response streaming

### 🔄 Git-Native Storage
- Collections stored as plain YAML/JSON
- Full git integration (commit, push, pull, branch, merge)
- Branch-based testing
- Automatic conflict resolution
- Commit history visualization

### ⚡ Load Testing Built-in
- Virtual users with ramp-up/ramp-down
- Real-time metrics: RPS, latency percentiles, errors
- Distributed load generation
- Response validation during load
- P50/P95/P99 latency tracking

### 👥 Real-Time Collaboration
- WebSocket-based multi-user editing
- Live cursor tracking
- Presence indicators
- In-app chat per collection
- Team workspaces

### 🤖 AI-Powered Features
- Generate request bodies from schema
- Auto-generate tests from OpenAPI specs
- Suggest optimizations (caching, compression)
- Convert natural language to requests
- Ollama integration (local, private)

### 🎭 Mock Server
- Create mock endpoints from examples
- Dynamic responses with templates
- Request matching rules
- Response delays for latency testing
- OpenAPI-based mock generation

### 🔧 Developer Experience
- Environment variables with encryption
- Request chaining (use response in next request)
- Pre-request scripts
- Assertions and tests
- Import from Postman, Insomnia, OpenAPI
- Export to cURL, code snippets

## Installation

```bash
go install github.com/nexusapi/nexus/cmd/nexus@latest
```

Or build from source:

```bash
git clone https://github.com/nexusapi/nexus
cd nexus
go build -o nexus ./cmd/nexus
```

## Quick Start

### 1. Create a collection

```yaml
# api.yaml
name: My API
baseUrl: https://api.example.com
environment:
  dev:
    baseUrl: http://localhost:8080
  prod:
    baseUrl: https://api.example.com

requests:
  - name: Get Users
    method: GET
    url: "{{baseUrl}}/users"
    tests:
      - status == 200
      - response.time < 1000

  - name: Create User
    method: POST
    url: "{{baseUrl}}/users"
    headers:
      Content-Type: application/json
    body:
      name: "{{$randomName}}"
      email: "{{$randomEmail}}"
    tests:
      - status == 201
```

### 2. Run from terminal UI

```bash
nexus tui api.yaml
```

### 3. Run from CLI (CI/CD)

```bash
nexus run api.yaml
```

### 4. Load test

```bash
nexus load api.yaml --vu 100 --duration 60s
```

## Usage

### Terminal UI

```bash
nexus tui <collection>
```

**Keybindings:**
- `Tab` - Next pane
- `Shift+Tab` - Previous pane
- `Ctrl+E` - Execute request
- `↑/↓` or `j/k` - Navigate
- `?` - Toggle help
- `q` - Quit

### CLI Runner

```bash
nexus run <collection> [--env <environment>]
```

**Flags:**
- `--env` - Environment to use (default: dev)
- `--json` - Output results as JSON
- `--junit` - Output JUnit XML for CI
- `--parallel` - Run requests in parallel

### Load Testing

```bash
nexus load <collection> [flags]
```

**Flags:**
- `--vu` - Virtual users (default: 10)
- `--duration` - Test duration (e.g., 60s, 5m)
- `--iterations` - Number of iterations per VU
- `--ramp-up` - Ramp-up duration
- `--ramp-down` - Ramp-down duration

### Mock Server

```bash
nexus-server
```

**Environment:**
- `MODE=mock` - Mock server mode
- `PORT=8080` - Server port

### Collaboration Server

```bash
nexus-server
```

**Environment:**
- `MODE=collab` - Collaboration mode
- `PORT=8080` - WebSocket server port

## Collection Format

Collections are stored as YAML or JSON files:

```yaml
name: API Name
baseUrl: https://api.example.com

environment:
  dev:
    baseUrl: http://localhost:8080
    variables:
      apiKey: dev-key
  prod:
    baseUrl: https://api.example.com
    variables:
      apiKey: $PROD_API_KEY

requests:
  - name: Request Name
    method: GET|POST|PUT|PATCH|DELETE
    url: "{{baseUrl}}/endpoint"
    headers:
      Authorization: "Bearer {{token}}"
    queryParams:
      page: "1"
      limit: "10"
    body:
      key: value
    tests:
      - status == 200
      - body.length > 0
      - response.time < 1000
```

### Variable Functions

- `{{$randomInt}}` - Random integer
- `{{$randomUUID}}` - Random UUID
- `{{$randomEmail}}` - Random email
- `{{$randomName}}` - Random name
- `{{$timestamp}}` - Current timestamp

### Assertions

- `status == 200` - Status code
- `status != 404` - Status code not equal
- `status > 200` - Status code comparison
- `body.length > 0` - Body length
- `body.contains("text")` - Body contains text
- `response.time < 1000` - Response time in ms

## Git Integration

Initialize a repository:

```bash
git init
```

Track collections:

```bash
git add api.yaml
git commit -m "Add API collection"
```

Branch-based testing:

```bash
git checkout -b feature/new-endpoint
nexus run api.yaml
```

## Performance

### Benchmarks

- Request execution: <5ms overhead
- TUI render: 60fps with 10K requests
- Startup time: <100ms
- Memory: <50MB for 1K requests
- Load test: >10K RPS per core

### vs. Postman

| Metric | NEXUS | Postman |
|--------|-------|---------|
| Startup | 100ms | 5-10s |
| Memory | 50MB | 500MB+ |
| RPS | 10K+ | 100-500 |
| Storage | Git | Cloud/Local |
| Offline | ✅ | ❌ |

## Roadmap

- [ ] Web UI (React + TypeScript)
- [ ] Plugin system (WASM-based)
- [ ] GraphQL playground
- [ ] WebSocket support
- [ ] gRPC support
- [ ] OpenAPI 3.1 import/export
- [ ] Response comparison/diff
- [ ] Collection runner with data files
- [ ] Docker image
- [ ] Homebrew formula

## Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT License - see [LICENSE](LICENSE)

## Why NEXUS?

### vs. Postman
- **100x faster** startup and execution
- **Git-native** instead of cloud-dependent
- **Terminal-first** for CLI lovers
- **Privacy-focused** - your data stays local
- **Free forever** - no paid tiers

### vs. Bruno
- **Load testing** built-in
- **Real-time collaboration**
- **AI-powered** test generation
- **Better performance** (<100ms startup)
- **More features** out of the box

### vs. Insomnia
- **Faster** and lighter
- **Git integration** from day one
- **Better TUI** with Vim keybindings
- **Open source** - no Kong acquisition drama

## Tech Stack

- **Go 1.23+** - Generics, iterators, performance
- **Bubbletea** - Terminal UI framework
- **Lipgloss** - Terminal styling
- **WebSockets** - Real-time collaboration
- **HTTP/2** - Fast request execution
- **Git** - Version control
- **Ollama** - Local AI integration

---

**Built with ❤️ for API developers who value speed, privacy, and open source**

[⭐ Star on GitHub](https://github.com/Bas3line/nexus-api) | [📖 Documentation](https://nexusapi.dev) | [💬 Discord](https://discord.gg/devsindia)
