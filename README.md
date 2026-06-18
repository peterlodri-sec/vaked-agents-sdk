# Vaked Agent SDK

Type-safe OpenRouter agent primitives for the Vaked swarm.  
**TypeScript + Zig. Context7-native. Langfuse-traced. Vault-secured. GPU cloud.**

[![genesis](https://img.shields.io/badge/genesis-7c242080-orange)](https://github.com/peterlodri-sec/vaked-agents-sdk)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![zig](https://img.shields.io/badge/zig-0.16.0-orange)](https://ziglang.org)

```bash
npm install @vaked/openrouter-ts
```

```typescript
import { createVakedAgent } from "@vaked/openrouter-ts";

const agent = createVakedAgent();
const answer = await agent.ask("How do I use std.Build in Zig 0.16?");
// → Context7 auto-injects live docs → authoritative answer
```

## Packages

| Package | Language | Purpose |
|---------|----------|---------|
| `sdk-ts/` | TypeScript | Primary agent SDK (`@vaked/openrouter-ts`) |
| `sdk-zig/` | Zig 0.16 | Native agent SDK (supersedes TS for prod) |
| `tui/` | TypeScript | Aider-style terminal agent |
| `daemon/` | Zig 0.16 | Production daemon (raw sockets, seccomp) |
| `vaked-docs/` | Go | Documentation index (Context7 alternative) |
| `ctx7cache/` | TypeScript | Context7 pre-fetch cache |

## Quick Start

```bash
# TypeScript SDK
cd sdk-ts && npm install && npm run build
npx orcli "What is a capability graph?"

# Zig SDK
cd sdk-zig && zig build
./zig-out/bin/orcli --model claude "Write a sorting function"

# TUI (Aider-style)
cd tui && npm install && npm run build
./dist/main.js
```

## Features

- **Conductor** — models choose their own (18 keyword routing)
- **Context7 pre-scan** — 19 library patterns auto-inject live docs
- **Langfuse tracing** — every call traced, guarded, never blocks
- **Vast.ai GPU cloud** — 6 tools for GPU management
- **OpenBao/Vault** — secrets never touch disk
- **Vaked Docs** — our own documentation index (no rate limits)
- **QuickJS embedded** — 2.6MB runtime, 0.36μs/call
- **Big Memory Arena** — 256MB hugepages on Linux
- **Binary sign + burn** — self-verifying binaries

## Genesis

```
GENESIS_SEAL: 7c242080
```

Built with DeepSeek V4 Pro via OpenRouter.
