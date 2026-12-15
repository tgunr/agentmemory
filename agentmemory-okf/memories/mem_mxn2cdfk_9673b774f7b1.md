---
type: Fact
title: # Testing Agentmemory Session and Observation Saving

source: hermes
session_id:
description: # Testing Agentmemory Session and Observation Saving

source: hermes
session_id: 20260715_160410_84a92a
resource: hermes://session/20260715_160410_84a92a

# Conversation

- **Session ID:** `20260715_1
resource: agentmemory://memory/mem_mxn2cdfk_9673b774f7b1
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/uv/Love State"]
timestamp: 2026-12-14T09:31:01.009Z
source: agentmemory
strength: 7
---
# Content

# Testing Agentmemory Session and Observation Saving

source: hermes
session_id: 20260715_160410_84a92a
resource: hermes://session/20260715_160410_84a92a

# Conversation

- **Session ID:** `20260715_160410_84a92a`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-15T21:04:11Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 629
- **CWD:** `/Volumes/projects/uv/Love State`
- **Tokens:** 425213 in / 50308 out
- **Est. cost:** $0.7724

---

### 👤 User — 2026-07-15T21:04:11Z

test agentmemory is savinf sessions and observations

### 🤖 Assistant — 2026-07-15T21:04:22Z

<details><summary>Reasoning</summary>

The user wants to test that agentmemory is saving sessions and observations. Let me check the agentmemory service status and test it.

From memory, I know:
- agentmemory config at ~/.agentmemory/.env
- It's launchd-managed (com.github.agentmemory + ~/.agentmemory/launchd-wrapper.sh)
- Never run a separate `node dist/index.mjs` in background
- Restart via `launchctl unload`/`load` the plist
- User expects viewer on port 3113 — verify via `curl -s http://localhost:3111/agentmemory/livez`
- `lsof -i :3113` if it walks
- Circuit breaker in-process; restart to clear
- `redis-cli DEL mem:metrics:mem::compress` wipes failure counter
- Data directory is /Users/davec/data/agentmemory

Let me first check if the service is running, then test saving a session and observation.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3111/agentmemory/livez 2>&1; echo \"---\"; lsof -i :3113 -P 2>&1 | head -5"
}
```

**Tool call: terminal**

```json
{
  "command": "launchctl list | grep agentmemory"
}
```

### 🤖 Assistant — 2026-07-15T21:04:28Z

<details><summary>Reasoning</summary>

Agentmemory is running. The livez shows status "ok" but viewerPort is null and viewerSkipped is true. The viewer is on port 3113. Let me now test the agentmemory API by saving a session and observation.

Let me check the API endpoints. I should load the agentmemory service debugging skill first.

</details>

**Tool call: skill_view**

```json
{
  "name": "agentmemory-service-debugging"
}
```

### 🤖 Assistant — 2026-07-15T21:04:32Z

<details><summary>Reasoning</summary>

Let me load the hermes-service-debugging skill which covers agentmemory debugging.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-service-debugging"
}
```

### 🤖 Assistant — 2026-07-15T21:04:40Z

<details><summary>Reasoning</summary>

The agentmemory service is running. Let me test the API endpoints to verify sessions and observations are being saved. I'll:

1. First check what data exists in Redis
2. Test the REST API for sessions and observations
3. Create a test session and observation to verify persistence

Let me start with checking the API and Redis state.

</details>

**Tool call: terminal**

```json
{
  "command": "# Check REST API health and current sessions\ncurl -s http://localhost:3111/agentmemory/livez | jq ."
}
```

**Tool call: terminal**

```json
{
  "command": "# Check Redis for state keys\nredis-cli KEYS \"state:mem:*\" 2>&1 | head -20"
}
```

**Tool call: terminal**

```json
{
  "command": "# Check Redis for legacy session keys\nredis-cli KEYS \"mem:sessions:*\" 2>&1 | head -10"
}
```

### 🤖 Assistant — 2026-07-15T21:04:50Z

<details><summary>Reasoning</summary>

Interesting - no Redis keys at all. Let me check if Redis is running and what the engine's data directory looks like. Also, `viewerSkipped: true` is concerning — the viewer port isn't set. Let me check the viewer on 3113 and the actual data directory.

</details>

**Tool call: terminal**

```json
{
  "command": "# Check viewer on 3113\ncurl -s http://localhost:3113/agentmemory/livez | jq ."
}
```

**Tool call: terminal**

```json
{
  "command": "# Check data directory\nls -la /Users/davec/data/agentmemory/data/ 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "# Check engine config\ncat ~/.agentmemory/iii-config.yaml 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "# Check what API endpoints are available\ncurl -s http://localhost:3111/agentmemory/ 2>&1 | head -20"
}
```

##
