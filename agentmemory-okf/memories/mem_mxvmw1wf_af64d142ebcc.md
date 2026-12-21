---
type: Fact
title: # Analyze token load for local-9c91fbd2

source: hermes
session_id: local-0889cb
description: # Analyze token load for local-9c91fbd2

source: hermes
session_id: local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2
resource: hermes://session/local-0889cb00142390b42537d8b3b6d4
resource: agentmemory://memory/mem_mxvmw1wf_af64d142ebcc
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-20T09:18:44.145Z
source: agentmemory
strength: 7
---
# Content

# Analyze token load for local-9c91fbd2

source: hermes
session_id: local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2
resource: hermes://session/local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2

# Conversation

- **Session ID:** `local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T07:39:01Z
- **Ended:** 2026-12-19T13:41:29Z
- **Messages:** 17
- **CWD:** `/home/davec`
- **Tokens:** 65367 in / 1781 out

---

### 👤 User — 2026-12-19T07:39:09Z

reference local-9c91fbd29e49ca084031b553bb296ea8467f84822e0b184a42da8b95e5053ab9
How is the token load looking now?

### 🤖 Assistant — 2026-12-19T07:39:34Z

**Tool call: search_files**

```json
{
  "path": "/home/davec",
  "pattern": "*9c91fbd29e49ca084031b553bb296ea8467f84822e0b184a42da8b95e5053ab9*",
  "target": "files"
}
```

**Tool call: search_files**

```json
{
  "path": "/home/davec/.hermes",
  "pattern": "9c91fbd29e49ca084031b553bb296ea8467f84822e0b184a42da8b95e5053ab9",
  "target": "content",
  "limit": 20
}
```

### 🤖 Assistant — 2026-12-19T07:40:48Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && ls *.db 2>/dev/null; sqlite3 state.db \".tables\" 2>/dev/null | head -20"
}
```

### 🤖 Assistant — 2026-12-19T07:40:52Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && sqlite3 state.db \"select count(*), sum(length(content)) from messages where session_id like '%9c91fbd29e49ca084031b553bb296ea8467f84822e0b184a42da8b95e5053ab9%';\" ; echo '--- per session'; sqlite3 state.db \"select session_id, count(*), sum(length(content)) from messages group by session_id order by 3 desc limit 8;\"; echo '--- usage'; sqlite3 state.db \"select * from session_model_usage limit 5;\" 2>&1 | head"
}
```

### 🤖 Assistant — 2026-12-19T07:40:59Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && sqlite3 state.db \"select role, count(*), sum(length(content)) from messages where session_id like '%9c91fbd%' group by role;\"; echo '--- tools/extra cols'; sqlite3 state.db \".schema messages\" | head -40"
}
```

### 🤖 Assistant — 2026-12-19T07:41:08Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && echo '--- active/compacted split'; sqlite3 state.db \"select active, compacted, _compressed_summary, count(*), sum(length(content)) from messages where session_id like '%9c91fbd%' group by 1,2,3;\"; echo '--- token_count'; sqlite3 state.db \"select sum(coalesce(token_count,0)), count(*) from messages where session_id like '%9c91fbd%' and active=1;\"; echo '--- tool breakdown'; sqlite3 state.db \"select tool_name, count(*), sum(length(content)) from messages where session_id like '%9c91fbd%' group by 1 order by 3 desc limit 10;\"; echo '--- policy'; sqlite3 state.db \"select * from session_admissions limit 3;\" 2>&1 | head -5"
}
```

### 🤖 Assistant — 2026-12-19T07:41:17Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && sqlite3 state.db \"select count(*), sum(length(content)), sum(length(reasoning)), sum(length(reasoning_content)), sum(length(tool_calls)), sum(length(api_content)) from messages where session_id like '%9c91fbd%';\"; echo '--- usage row'; sqlite3 state.db \"select * from session_model_usage where session_id like '%9c91fbd%' or session_id like '%0889cb%';\""
}
```

### 🤖 Assistant — 2026-12-19T07:41:24Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && echo '--- current session msgs'; sqlite3 state.db \"select role, count(*), sum(length(content)) from messages where session_id='local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2' group by role;\"; echo '--- model limits'; grep -rn -i -E \"subq-savant|subquadratic\" config.yaml 2>/dev/null | head; echo '--- compression cfg'; grep -n -A12 -i \"compression\" config.yaml | head -40"
}
```

### 🤖 Assistant — 2026-12-19T07:41:29Z

Token load is light on both counts:

**This session** (the live one): ~4K tokens of context so far — 118K in across 6 API calls, 1.2K out, 320 cached. Nothing near a limit.

**The referenced session** `local-9c91fbd…`: 74 messages, ~52 KB of content, but once reasoning/tool_calls fields are counted it's ~1
