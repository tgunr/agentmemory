---
type: Fact
title: # Agentmemory Dashboard Shows No Data

source: hermes
session_id: 20260716_04281
description: # Agentmemory Dashboard Shows No Data

source: hermes
session_id: 20260716_042814_149d50
resource: hermes://session/20260716_042814_149d50

# Conversation

- **Session ID:** `20260716_042814_149d50`
-
resource: agentmemory://memory/mem_mxn2ch4g_1e67c2534c15
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/uv/Love State"]
timestamp: 2026-12-14T09:31:18.210Z
source: agentmemory
strength: 7
---
# Content

# Agentmemory Dashboard Shows No Data

source: hermes
session_id: 20260716_042814_149d50
resource: hermes://session/20260716_042814_149d50

# Conversation

- **Session ID:** `20260716_042814_149d50`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-16T09:28:14Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 688
- **CWD:** `/Volumes/projects/uv/Love State`
- **Tokens:** 511263 in / 35286 out
- **Est. cost:** $0.9695

---

### 👤 User — 2026-07-16T09:28:15Z

http://localhost:3113/#dashboard shows no data from previous session work

### 🤖 Assistant — 2026-07-16T09:28:26Z

<details><summary>Reasoning</summary>

The user is saying that the agentmemory dashboard at http://localhost:3113/#dashboard shows no data from previous session work. Let me investigate what's going on.

From memory, I know:
- agentmemory runs on port 3113
- Data directory is /Users/davec/data/agentmemory
- The user has 5 profiles: ai, cc, cnc, default, personal

Let me check:
1. Is the agentmemory service actually running?
2. Is the data directory populated?
3. What does the dashboard actually show?

Let me start by checking the service status and the data directory.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:3113/health 2>&1 | head -20"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/data/agentmemory/ 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "launchctl list | grep -i agent 2>&1"
}
```

### 🤖 Assistant — 2026-07-16T09:28:36Z

<details><summary>Reasoning</summary>


I see the agentmemory service is running. The data directory at `/Users/davec/data/agentmemory` exists but only has an empty `data` subdirectory. Let me check the actual data files and also look at what config the running service is using.


</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/projects/agentmemory-verify/verify-data-location.sh 2>&1 || true"
}
```

### 🤖 Assistant — 2026-07-16T09:28:39Z

<details><summary>Reasoning</summary>


Let me check the memory skill for the script and also look at the launchd plist to see where the data directory is configured.


</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py"
}
```

### 🤖 Assistant — 2026-07-16T09:28:45Z

<details><summary>Reasoning</summary>


Let me check where the agentmemory launchd plist is and what data directory it points to.


</details>

**Tool call: shell**

```json
{
  "command": "cat ~/Library/LaunchAgents/com.github.agentmemory.plist 2>&1"
}
```

### 🤖 Assistant — 2026-07-16T09:28:45Z

<details><summary>Reasoning</summary>


Let me use the terminal tool.


</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/Library/LaunchAgents/com.github.agentmemory.plist 2>&1"
}
```

### 🤖 Assistant — 2026-07-16T09:28:47Z

<details><summary>Reasoning</summary>


Good, the launchd plist specifies AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory. Let me check the launchd wrapper script and see where the actual data is.


</details>

**Tool call: terminal**

```json
{
  "command": "cat /Users/davec/.agentmemory/launchd-wrapper.sh 2>&1"
}
```

### 🤖 Assistant — 2026-07-16T09:28:50Z

<details><summary>Reasoning</summary>


The launchd wrapper sets `AGENTMEMORY_DATA_DIR="/Users/davec/data/agentmemory"` which matches what the user wants. Now let me check where the actual data is stored and see if there's a mismatch. Let me also check the .env files and other config locations.


</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/.agentmemory/iii-config.yaml 2>&1 || echo \"NOT FOUND\""
}
```

### 🤖 Assistant — 2026-07-16T09:28:53Z

<details><summary>Reasoning</summary>


Good, the config looks correct. Let me check what data actually exists in the data directory and see if there's a mismatch.


</details>

**Tool call: terminal**

```json
{
  "command": "ls -laR /Users/davec/data/agentmemory/data/ 2>&1 | head -100"
}
```

### 🤖 Assistant — 2026-07-16T09:28:56Z

<details><summary>Reasoning</summary>


Interesting - there IS data in the data director
