---
type: Fact
title: # Agentmemory Testing Summary

source: hermes
session_id: 20260715_164244_0f7846
description: # Agentmemory Testing Summary

source: hermes
session_id: 20260715_164244_0f7846
resource: hermes://session/20260715_164244_0f7846

# Conversation

- **Session ID:** `20260715_164244_0f7846`
- **Sourc
resource: agentmemory://memory/mem_mxn2cewf_0f6723d4022f
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/uv/Love State"]
timestamp: 2026-12-14T09:31:06.511Z
source: agentmemory
strength: 7
---
# Content

# Agentmemory Testing Summary

source: hermes
session_id: 20260715_164244_0f7846
resource: hermes://session/20260715_164244_0f7846

# Conversation

- **Session ID:** `20260715_164244_0f7846`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-15T21:42:45Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 201
- **CWD:** `/Volumes/projects/uv/Love State`
- **Tokens:** 217655 in / 42290 out
- **Est. cost:** $0.3760

---

### 👤 User — 2026-07-15T21:42:45Z

Look at previous session and test agentmemory

### 🤖 Assistant — 2026-07-15T21:42:52Z

<details><summary>Reasoning</summary>

The user wants me to look at previous sessions related to agentmemory testing, and then test agentmemory. Let me search for recent sessions about agentmemory first.

</details>

**Tool call: session_search**

```json
{
  "query": "agentmemory test",
  "limit": 5,
  "sort": "newest"
}
```

### 🤖 Assistant — 2026-07-15T21:43:01Z

<details><summary>Reasoning</summary>

Let me analyze the previous session results. The most recent session is "Testing Agentmemory Session and Observation Saving" from July 15, 2026 at 04:04 PM. Let me read the full session to understand what was tested and what the current state is.

From the bookend_end of that session, I can see the assistant's final summary:
- Agentmemory is running via launchd
- REST API: http://localhost:3111 ✓
- Viewer: http://localhost:3113 (listening but showing `viewerSkipped: true`)
- Embeddings: Working with local provider (384-dim vectors)
- All data: Unified at `/Users/davec/data/agentmemory/data/`
- Core features all functional

The user is now asking me to "look at previous session and test agentmemory". So I should:
1. Check the current state of agentmemory (is it running?)
2. Test the core functions (sessions, observations, search, etc.)
3. Verify the data location is consistent
4. Report any issues

Let me start by checking the current state and running tests.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3111/agentmemory/livez | jq ."
}
```

**Tool call: terminal**

```json
{
  "command": "lsof -i :3111 -sTCP:LISTEN -P -n 2>&1; echo \"---\"; lsof -i :3113 -sTCP:LISTEN -P -n 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "curl -s -o /dev/null -w \"HTTP %{http_code}\" http://localhost:3113/ 2>&1"
}
```

### 🤖 Assistant — 2026-07-15T21:43:11Z

<details><summary>Reasoning</summary>


Good, the agentmemory service is running. There's still the known issue where `viewerSkipped: true` is reported but the viewer IS actually running (HTTP 200 on 3113). This was the unresolved issue from the previous session. The viewer works but the liveness check reports the wrong state.

Let me now test the actual functionality - saving a memory with embedding and searching to verify it works:


</details>

**Tool call: terminal**

```json
{
  "command": "curl -s -X POST http://localhost:3111/agentmemory/remember \\\n  -H \"Authorization: [REDACTED_SECRET]\" \\\n  -H \"Content-Type: application/json\" \\\n  -d '{\"content\":\"Love State test memory - white oak UV printing requires proper surface preparation with adhesion promoter.\", \"type\":\"fact\", \"concepts\":[\"uv-printing\",\"white-oak\",\"test\"], \"files\":[\"design/test.svg\"]}' | jq '.memory.id // .'"
}
```

### 🤖 Assistant — 2026-07-15T21:43:14Z

<details><summary>Reasoning</summary>


Memory was saved. Now let me check if embedding happened and test the search:


</details>

**Tool call: terminal**

```json
{
  "command": "tail -50 /tmp/agentmemory.stderr.log 2>&1 | grep -E \"embed|vector|saved|warn|EADDRINUSE\" | tail -20"
}
```

### 🤖 Assistant — 2026-07-15T21:43:16Z

<details><summary>Reasoning</summary>


The log output is empty. Let me check if there's a more complete log file or check the current stderr log location.


</details>

**Tool call: terminal**

```json
{
  "command": "ls -la /tmp/agentmemory*.log 2>&1; echo \"---\"; cat /tmp/agentmemory.stderr.log 2>&1 | tail -30"
}
```

### 🤖 Assistant — 2026-07-15T21:43:19Z

<details><summary>Reasoning<
