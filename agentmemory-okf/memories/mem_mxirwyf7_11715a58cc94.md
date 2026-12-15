---
type: Fact
title: # Resolve agentmemory log file disk usage

source: hermes
session_id: local-5fab
description: # Resolve agentmemory log file disk usage

source: hermes
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
resource: hermes://session/local-5fabe598064f345bb2a50d7d85
resource: agentmemory://memory/mem_mxirwyf7_11715a58cc94
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-11T09:18:24.479Z
source: agentmemory
strength: 7
---
# Content

# Resolve agentmemory log file disk usage

source: hermes
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
resource: hermes://session/local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8

# Conversation

- **Session ID:** `local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-09T08:46:10Z
- **Ended:** 2026-12-10T14:57:33Z
- **Messages:** 60
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 85459 in / 6688 out

---

### 👤 User — 2026-12-09T08:46:12Z

look in your memory for problems with agentmemory. It's still filling up my hard drive. I need this log file to be eliminated or something

### 🤖 Assistant — 2026-12-09T08:46:22Z

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.agentmemory 2>/dev/null; echo ---; du -sh ~/.agentmemory 2>/dev/null; echo ---; find ~/.agentmemory -type f -size +10M -exec ls -lh {} \\; 2>/dev/null | sort -k5 -h | tail -20"
}
```

**Tool call: terminal**

```json
{
  "command": "df -h / /System/Volumes/Data 2>/dev/null; echo ---; du -sh ~/.hermes 2>/dev/null; find ~/.hermes ~/Library/Logs -type f \\( -name '*agentmemory*' -o -name '*memory*.log' \\) -size +5M -exec ls -lh {} \\; 2>/dev/null | head"
}
```

### 🤖 Assistant — 2026-12-09T08:47:05Z

**Tool call: terminal**

```json
{
  "command": "du -sh ~/.hermes/* 2>/dev/null | sort -h | tail -15; echo ---; ls -lh ~/.hermes/*.log 2>/dev/null; echo ---; find ~/.hermes -type f -name '*.log' -size +1M -exec ls -lh {} \\; 2>/dev/null | awk '{print $5, $9}' | sort -h | tail -15"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -iE 'path|dir|log|home' ~/.agentmemory/.env 2>/dev/null | grep -viE 'key|token|secret|password' | head -20; echo ---; cat ~/.agentmemory/iii-config.yaml"
}
```

### 👤 User — 2026-12-09T08:48:38Z

look in your memory for problems with /tmp/agentmemory.log  It's still filling up my hard drive. I need this log file to be controlled such that it doesn't grow to such huge proportions.

### 🤖 Assistant — 2026-12-09T08:48:54Z

**Tool call: terminal**

```json
{
  "command": "ls -la /tmp/agentmemory.log* 2>/dev/null; du -h /tmp/agentmemory.log 2>/dev/null; df -h / | tail -1; echo ---; ls -la ~/Library/LaunchAgents/ | grep -i agentmemory; echo ---; ls -la /etc/newsyslog.d 2>/dev/null; echo ---; which logrotate newsyslog 2>/dev/null"
}
```

**Tool call: search_files**

```json
{
  "limit": 40,
  "path": "/Users/davec",
  "pattern": "agentmemory\\.log",
  "target": "content"
}
```

### 🤖 Assistant — 2026-12-09T08:50:04Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /tmp/ 2>/dev/null | head -30; echo ---; ls -la /private/tmp/agentmemory.log 2>/dev/null; echo ---; launchctl print gui/$(id -u)/com.github.agentmemory 2>/dev/null | head -40"
}
```

### 🤖 Assistant — 2026-12-09T08:50:25Z

**Tool call: terminal**

```json
{
  "command": "cat /Users/davec/.agentmemory/launchd-wrapper.sh; echo ---; tail -5 /tmp/agentmemory.stdout.log; echo ---; cut -c1-160 /tmp/agentmemory.stdout.log | awk '{print $3,$4,$5}' | sort | uniq -c | sort -rn | head -15; echo ---; du -h /tmp/agentmemory.stdout.log /tmp/agentmemory.stderr.log; echo ---; grep -c . /tmp/agentmemory.stdout.log"
}
```

### 🤖 Assistant — 2026-12-09T08:51:34Z

**Tool call: terminal**

```json
{
  "command": "grep -n -i -E \"log|level|verbose\" /Users/davec/MCP_Local/agentmemory/iii-config.yaml | head -20; echo ---; /Users/davec/.local/bin/iii --help 2>&1 | head -40; echo ---; lsof -p $(pgrep -f \"iii --config\" | head -1) 2>/dev/null | grep -E \"stdout|stderr|log\""
}
```

### 🤖 Assistant — 2026-12-09T08:51:40Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/MCP_Local/agentmemory/iii-config.yaml"
}
```

### 🤖 Assistant — 2026-12-09T08:51:45Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/MCP_Local/agentmemory; grep -rn -E \"RUST_LOG|log_level|logs_console_output|EnvFilter|LOG_LEVEL\" --include=*.rs --include=*.md --include=*.yaml --include=*.ts src docs 2>/dev/null | head -20; echo ---; strings /Users/
