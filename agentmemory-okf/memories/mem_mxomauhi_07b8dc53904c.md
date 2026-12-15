---
type: Fact
title: # Compare agentmemory repository with current version

source: hermes
session_id
description: # Compare agentmemory repository with current version

source: hermes
session_id: local-7a6623d7cf999611058af9304ee88a8e2a513f1c4e6d4a144d58c838fa951ba6
resource: hermes://session/local-7a6623d7cf9996
resource: agentmemory://memory/mem_mxomauhi_07b8dc53904c
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-15T11:27:51.091Z
source: agentmemory
strength: 7
---
# Content

# Compare agentmemory repository with current version

source: hermes
session_id: local-7a6623d7cf999611058af9304ee88a8e2a513f1c4e6d4a144d58c838fa951ba6
resource: hermes://session/local-7a6623d7cf999611058af9304ee88a8e2a513f1c4e6d4a144d58c838fa951ba6

# Conversation

- **Session ID:** `local-7a6623d7cf999611058af9304ee88a8e2a513f1c4e6d4a144d58c838fa951ba6`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T19:18:51Z
- **Ended:** 2026-12-14T20:46:41Z
- **Messages:** 11
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 63451 in / 1203 out
- **Est. cost:** $0.0085

---

### 👤 User — 2026-12-14T19:18:53Z

@url:`https://github.com/rohitg00/agentmemory` is the same as the AM I now have?

--- Context Warnings ---
- @url:`https://github.com/rohitg00/agentmemory`: Brave Search (Free) is a search-only backend and cannot extract URL content. Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

### 🤖 Assistant — 2026-12-14T19:19:01Z

**Tool call: web_search**

```json
{
  "query": "rohitg00 agentmemory github repository"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -n -A6 -i \"agentmemory\" ~/.hermes/config.yaml | head -60; echo ---; pip show agentmemory 2>/dev/null | head -8; echo ---; ls ~/.hermes/agentmemory 2>/dev/null | head; echo ---; which agentmemory"
}
```

### 🤖 Assistant — 2026-12-14T19:19:05Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/MCP_Local/agentmemory 2>/dev/null && { git remote -v; git log -1 --format='%h %ad %s' --date=short; grep -m1 '\"version\"' package.json; grep -m1 '\"name\"' package.json; }; echo ---; agentmemory --version 2>&1 | head -3; echo ---; readlink -f /opt/homebrew/bin/agentmemory"
}
```

### 🤖 Assistant — 2026-12-14T19:19:08Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/MCP_Local/agentmemory && git fetch upstream --quiet 2>&1 | tail -2; git rev-parse --short HEAD upstream/main 2>/dev/null; git log --oneline upstream/main..HEAD 2>/dev/null | head -10; echo \"---behind---\"; git log --oneline HEAD..upstream/main 2>/dev/null | wc -l; echo ---; npm ls -g @agentmemory/agentmemory 2>/dev/null | head -3"
}
```

### 🤖 Assistant — 2026-12-14T19:19:16Z

**Tool call: terminal**

```json
{
  "command": "grep -m1 '\"version\"' /opt/homebrew/lib/node_modules/@agentmemory/agentmemory/package.json"
}
```

### 🤖 Assistant — 2026-12-14T19:19:20Z

Yes — it's the same project, and you have it from that repo (via your fork).

- **Upstream**: rohitg00/agentmemory = npm `@agentmemory/agentmemory` (TypeScript, Apache-2.0), the memory server your Hermes `agentmemory` MCP talks to at `http://localhost:3111`.
- **Your copy**: `/Users/davec/MCP_Local/agentmemory` has `upstream` = rohitg00/agentmemory and `origin` = your fork `tgunr/agentmemory`. Checked out at `28ffc53`, v0.9.33, 0 commits ahead / **560 commits behind** upstream/main.
- **Your CLI**: `/opt/homebrew/bin/agentmemory` → homebrew global install, **v0.9.21** (older than the source checkout).

So same codebase, just two different vintages on the machine. If you want, I can update the checkout (`git pull upstream main`) and reinstall the CLI to the latest release.
