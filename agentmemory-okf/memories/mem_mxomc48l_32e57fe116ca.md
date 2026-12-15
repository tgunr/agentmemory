---
type: Fact
title: # Fix Hermes sandbox extension error

source: hermes
session_id: local-c42f16385
description: # Fix Hermes sandbox extension error

source: hermes
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
resource: hermes://session/local-c42f16385ea7b8aca2700353981a217
resource: agentmemory://memory/mem_mxomc48l_32e57fe116ca
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-15T11:28:50.870Z
source: agentmemory
strength: 7
---
# Content

# Fix Hermes sandbox extension error

source: hermes
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
resource: hermes://session/local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d

# Conversation

- **Session ID:** `local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T15:37:06Z
- **Ended:** 2026-12-14T16:29:22Z
- **Messages:** 54
- **CWD:** `/Users/davec`
- **Tokens:** 120772 in / 11049 out
- **Est. cost:** $0.0305

---

### 👤 User — 2026-12-14T15:38:19Z

$ hermes desktop
⚠ A previous `hermes update` pulled new code but did not restart running gateways.
  Gateways may still be serving pre-update modules (mixed sys.modules).
  Run `hermes update` or `hermes gateway restart`.
✓ Desktop packaged app is up to date (content stamp matches)
→ Launching packaged Hermes Desktop: /Applications/Hermes.app/Contents/MacOS/Hermes
sandbox_extension_issue_file_to_process failed for /Applications/Hermes.app: 1 (Operation not permitted)
[hermes] install stamp: 97b7187a78cc (main) from local

### 🤖 Assistant — 2026-12-14T15:38:30Z

**Tool call: skill_view**

```json
{
  "name": "hermes-desktop"
}
```

**Tool call: terminal**

```json
{
  "command": "ps aux | grep -i \"[H]ermes.app\" | head -20; echo \"---\"; ls -ld /Applications/Hermes.app; echo \"---\"; codesign -dv /Applications/Hermes.app 2>&1 | head -15"
}
```

### 🤖 Assistant — 2026-12-14T15:38:36Z

**Tool call: terminal**

```json
{
  "command": "pgrep -fl \"MacOS/[H]ermes\" ; echo \"--- rc=$?\"; tail -25 ~/.hermes/logs/desktop.log 2>/dev/null; echo \"--- gateway:\"; hermes gateway status 2>&1 | head -20"
}
```

### 🤖 Assistant — 2026-12-14T15:38:49Z

**Tool call: terminal**

```json
{
  "command": "date; echo \"---\"; pgrep -fl \"Hermes\" | grep -v -i hermes-agent | head -20; echo \"--- crashes:\"; ls -lt ~/Library/Logs/DiagnosticReports/ 2>/dev/null | grep -i hermes | head -5; echo \"--- boot lines:\"; grep -E \"^\\[boot\\]|renderer.boot|backend.ready\" ~/.hermes/logs/desktop.log | tail -8"
}
```

### 🤖 Assistant — 2026-12-14T15:39:06Z

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'process CONTAINS \"Hermes\"' --last 15m --style compact 2>/dev/null | tail -30; echo \"=== gui domain:\"; launchctl print gui/$(id -u) >/dev/null 2>&1 && echo \"gui domain OK\" || echo \"gui domain ABSENT\"; ls -l /dev/console",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-14T15:39:17Z

**Tool call: terminal**

```json
{
  "command": "ps -p 27976 -o pid,args= 2>/dev/null || echo \"27976 gone\"; echo \"---\"; ps aux | grep -i \"[H]ermes.app\" | awk '{print $2, $3, $4, substr($0, index($0,$11))}' | head; echo \"--- open windows:\"; osascript -e 'tell application \"System Events\" to get name of every process whose name contains \"Hermes\"' 2>&1"
}
```

### 🤖 Assistant — 2026-12-14T15:39:32Z

**Tool call: terminal**

```json
{
  "command": "hostname; echo \"--- update marker:\"; ls -la ~/.hermes/.hermes-update-in-progress 2>&1; tail -5 ~/.hermes/logs/update.log 2>/dev/null; echo \"--- errors in macos log for Hermes:\"; log show --predicate 'process == \"Hermes\"' --last 10m --style compact 2>/dev/null | grep -iE \"error|fault|exit|terminat|crash|killed\" | tail -20",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-14T15:39:43Z

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'eventMessage CONTAINS \"Hermes\" AND (eventMessage CONTAINS[c] \"exit\" OR eventMessage CONTAINS[c] \"terminat\" OR eventMessage CONTAINS[c] \"crash\")' --last 20m --style compact 2>/dev/null | tail -20; echo \"=== desktop.log tail since 09:34:\"; awk '$1\" \"$2 >= \"2026-12-14 09:34\"' ~/.hermes/logs/desktop.log | tail -15; echo \"=== journal of app launches:\"; ls -lt ~/Library/Application\\ Support/Hermes/ 2>/dev/null | head",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-14T15:39:57Z

**Tool call: terminal**

```json
{
  "command": "ls -lt ~/Library/Application\\ Support/Hermes/Crashpad/completed 2>/dev/null | head; ls -lt ~/Library/Logs/DiagnosticReports/ 2>/dev/null | head -5; echo \"=== last desktop.log lines before exit:\"; grep -n \"2026-12-14 09:3
