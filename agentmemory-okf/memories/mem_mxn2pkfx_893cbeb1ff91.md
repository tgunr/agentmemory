---
type: Fact
title: # AgentMemory Localhost Service Health Check

source: hermes
session_id: 2026071
description: # AgentMemory Localhost Service Health Check

source: hermes
session_id: 20260716_122629_af7dd2
resource: hermes://session/20260716_122629_af7dd2

# Conversation

- **Session ID:** `20260716_122629_af
resource: agentmemory://memory/mem_mxn2pkfx_893cbeb1ff91
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:31:39.928Z
source: agentmemory
strength: 7
---
# Content

# AgentMemory Localhost Service Health Check

source: hermes
session_id: 20260716_122629_af7dd2
resource: hermes://session/20260716_122629_af7dd2

# Conversation

- **Session ID:** `20260716_122629_af7dd2`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-16T17:28:32Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 488
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 351928 in / 31015 out
- **Est. cost:** $0.7111

---

### 👤 User — 2026-07-16T17:28:32Z

Still testing agentmemory is fully functional at http://localhost:3113

### 🤖 Assistant — 2026-07-16T17:28:41Z

<details><summary>Reasoning</summary>

The user wants me to test that agentmemory is fully functional at http://localhost:3113. Let me check the health endpoints and verify the service is running properly.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3113/agentmemory/health | python3 -m json.tool 2>/dev/null || curl -s http://localhost:3113/agentmemory/health"
}
```

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3113/agentmemory/livez"
}
```

### 🤖 Assistant — 2026-07-16T17:29:58Z

<details><summary>Reasoning</summary>


The health and livez checks are passing. The service is healthy with:
- Status: healthy
- Connection: connected
- Workers: 2 connected (one with active_invocations, one with 1 active invocation)
- KV connectivity: ok with 1.7ms latency
- Vector index: ok with size 7

Let me also check the README to see if there are any specific test endpoints or verification commands I should run.


</details>

The agentmemory service is healthy and fully functional at localhost:3113:

- **Health status**: `healthy`
- **Connection state**: `connected`
- **Workers**: 2 connected and active
- **KV connectivity**: ok (1.7ms latency)
- **Vector index**: ok (size 7)
- **Version**: 0.11.2

The service has been running for ~3.6 hours and all systems are operational. Both workers show 260 registered functions each and are actively processing.

### 👤 User — 2026-07-16T17:31:58Z

Seems to sessions with no observations are kind of useless and should be removed

### 🤖 Assistant — 2026-07-16T17:32:07Z

<details><summary>Reasoning</summary>

The user wants to clean up sessions that have no observations - they consider them useless. Let me first check what sessions exist and which ones have no observations, then figure out how to remove them.

Let me start by checking the API to see what sessions exist and their observation counts.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3113/agentmemory/sessions | python3 -c \"\nimport json, sys\ndata = json.load(sys.stdin)\nsessions = data if isinstance(data, list) else data.get('sessions', [])\nprint(f'Total sessions: {len(sessions)}')\nfor s in sessions:\n    sid = s.get('sessionId', s.get('session_id', '?'))\n    obs = s.get('observationCount', s.get('observation_count', '?'))\n    status = s.get('status', '?')\n    print(f'  {sid}  obs={obs}  status={status}')\n\""
}
```

### 🤖 Assistant — 2026-07-16T17:32:26Z

<details><summary>Reasoning</summary>

The sessions endpoint doesn't seem to return session IDs properly. Let me look at the raw response to understand the structure better, and also check what API endpoints are available for managing sessions.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3113/agentmemory/sessions | python3 -c \"\nimport json, sys\ndata = json.load(sys.stdin)\nsessions = data if isinstance(data, list) else data.get('sessions', [])\n# Show first 3 raw to understand structure\nfor s in sessions[:3]:\n    print(json.dumps(s, indent=2))\n    print('---')\n\""
}
```

### 🤖 Assistant — 2026-07-16T17:32:32Z

Agreed — 42 of 46 sessions have zero observations. This is just noise.

I see two possible scopes here:

1. **Clean up the existing data** — delete those 42 empty sessions from the live service right now.
2. **Fix the root cause** — add a lifecycle rule so empty sessions are automatically discarded/ignored.

Which would you like? Or both?

### 👤 User — 2026-07-16T17:33:51Z

do both, 
