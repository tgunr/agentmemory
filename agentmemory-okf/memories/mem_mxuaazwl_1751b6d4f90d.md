---
type: Fact
title: # Fix kilo usage meter menu bar

source: hermes
session_id: local-1f4efe0e4f90e4
description: # Fix kilo usage meter menu bar

source: hermes
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
resource: hermes://session/local-1f4efe0e4f90e49b5fe873f52bd1ddc51576
resource: agentmemory://memory/mem_mxuaazwl_1751b6d4f90d
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-19T10:38:40.055Z
source: agentmemory
strength: 7
---
# Content

# Fix kilo usage meter menu bar

source: hermes
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
resource: hermes://session/local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d

# Conversation

- **Session ID:** `local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T19:01:26Z
- **Ended:** 2026-12-14T20:46:41Z
- **Messages:** 69
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 51182 in / 12787 out
- **Est. cost:** $0.0259

---

### 👤 User — 2026-12-14T19:01:27Z

Kilo usage meter in the menu bar it is not updating. It's showing that it's using Kilocode not Kilo

### 🤖 Assistant — 2026-12-14T19:01:33Z

**Tool call: skill_view**

```json
{
  "name": "macos-menubar-apps"
}
```

**Tool call: search_files**

```json
{
  "path": "/Users/davec",
  "pattern": "*usage*meter*",
  "target": "files"
}
```

**Tool call: search_files**

```json
{
  "output_mode": "files_only",
  "path": "/Users/davec",
  "pattern": "Kilocode|Kilo Code|kilocode",
  "target": "content"
}
```

### 🤖 Assistant — 2026-12-14T19:02:37Z

**Tool call: terminal**

```json
{
  "command": "ls ~/Applications 2>/dev/null; echo ---; ls /Applications | grep -i kilo; echo ---; ps -eo pid,command | grep -i -E 'kilo|usage|meter' | grep -v grep"
}
```

**Tool call: search_files**

```json
{
  "path": "/Users/davec/sources",
  "pattern": "*kilo*",
  "target": "files",
  "limit": 80
}
```

### 🤖 Assistant — 2026-12-14T19:03:44Z

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes/scripts/ | grep -i kilo; echo ---; file /Users/davec/.hermes/scripts/KiloUsageBar; echo ---; ps -o pid,lstart,command -p 5168"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/scripts/KiloUsageBar"
}
```

### 🤖 Assistant — 2026-12-14T19:03:47Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes/scripts; cat kilo_usage_status.json; echo ---; cat kilo_usage_status.txt; echo ---; cat .kilo_balance_cache.json; echo ---; find KiloUsageBar.src -type f | head -50"
}
```

### 🤖 Assistant — 2026-12-14T19:03:50Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/scripts/KiloUsageBar.src/main.swift"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/scripts/kilo_usage.py"
}
```

### 🤖 Assistant — 2026-12-14T19:03:54Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/scripts; date; ls -l kilo_usage_status.json; echo ---; python3 kilo_usage.py; echo \"exit=$?\"; echo ---; sqlite3 -readonly ~/.hermes/state.db \"select billing_provider, count(*) from session_model_usage group by 1;\"; echo ---; sqlite3 -readonly ~/.hermes/state.db \"select model,billing_provider,task,last_seen from session_model_usage order by last_seen desc limit 12;\""
}
```

### 🤖 Assistant — 2026-12-14T19:04:03Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/scripts; cat kilo_usage_status.json; echo; echo ---; cat ~/.hermes/runtime/active_sessions.json 2>/dev/null | head -c 2000; echo ---; sqlite3 -readonly ~/.hermes/state.db \"select id, model, billing_provider, input_tokens, output_tokens, last_activity_at from sessions where archived=0 and hidden=0 order by coalesce(last_activity_at,started_at) desc limit 5;\""
}
```

### 🤖 Assistant — 2026-12-14T19:04:05Z

**Tool call: terminal**

```json
{
  "command": "sqlite3 -readonly ~/.hermes/state.db \".schema session_model_usage\"; echo ---; sqlite3 -readonly ~/.hermes/state.db \".schema sessions\" | head -40"
}
```

### 🤖 Assistant — 2026-12-14T19:04:08Z

**Tool call: terminal**

```json
{
  "command": "S=agent:main:local:dm:local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d; sqlite3 -readonly ~/.hermes/state.db \"select model,billing_provider,billing_base_url,billing_mode,task,api_call_count,input_tokens,output_tokens,last_seen from session_model_usage where session_id='$S' order by last_seen desc;\""
}
```

### 🤖 Assistant — 2026-12-14T19:04:22Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/scripts; hermes config get model.provider 2>&1 | tail -3; hermes config get model.default 2>&1 | 
