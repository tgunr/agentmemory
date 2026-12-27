---
type: Fact
title: # Fix Permission denied Errno 13 error

source: hermes
session_id: local-be2cb76
description: # Fix Permission denied Errno 13 error

source: hermes
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
resource: hermes://session/local-be2cb76ffba8afe9eb0c0d456f13b
resource: agentmemory://memory/mem_mxzxag1u_a5e182786b8a
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-23T09:20:55.743Z
source: agentmemory
strength: 7
---
# Content

# Fix Permission denied Errno 13 error

source: hermes
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
resource: hermes://session/local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe

# Conversation

- **Session ID:** `local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T10:18:41Z
- **Ended:** 2026-12-22T14:50:36Z
- **Messages:** 453
- **CWD:** `/home/davec`
- **Tokens:** 167208 in / 179212 out
- **Est. cost:** $0.1007

---

### 👤 User — 2026-12-22T10:18:48Z

In my kanban task I get this error:
workspace: [Errno 13] Permission denied: '/Users/davec/projects'
How do I correct and get the task running.

### 👤 User — 2026-12-22T10:18:48Z

In my kanban task I get this error:
workspace: [Errno 13] Permission denied: '/Users/davec/projects'
How do I correct and get the task running.

### 🤖 Assistant — 2026-12-22T10:19:07Z

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/projects 2>&1; echo \"---\"; ls -ld /Volumes/projects 2>&1; echo \"---\"; ls -ld ~/.hermes 2>&1",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes 2>&1 | head -40; echo \"---KANBAN---\"; find /Users/davec/.hermes -maxdepth 2 -iname '*kanban*' 2>/dev/null",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T10:19:07Z

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/projects 2>&1; echo \"---\"; ls -ld /Volumes/projects 2>&1; echo \"---\"; ls -ld ~/.hermes 2>&1",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes 2>&1 | head -40; echo \"---KANBAN---\"; find /Users/davec/.hermes -maxdepth 2 -iname '*kanban*' 2>/dev/null",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T10:19:16Z

**Tool call: terminal**

```json
{
  "command": "ls /Users/davec/projects 2>&1 | head -5; echo \"exit=$?\"; echo \"---MOUNT---\"; mount | grep -i projects; echo \"---TESTFILE---\"; touch /Volumes/projects/.hermes_perm_test 2>&1 && echo \"write ok\" && rm -f /Volumes/projects/.hermes_perm_test",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 kanban.db \".tables\" 2>&1; echo \"---\"; sqlite3 kanban.db \"select id, title, status, assignee, workspace_kind, workspace_path from tasks where workspace_path is not null and workspace_path != '' order by updated_at desc limit 20;\" 2>&1",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T10:19:23Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 kanban.db \".schema tasks\" 2>&1",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 -line kanban.db \"select * from tasks order by rowid desc limit 3;\" 2>&1 | head -120",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T10:19:29Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 -line kanban.db \"select id,title,status,assignee,workspace_kind,workspace_path,consecutive_failures,last_failure_error,block_kind,created_at from tasks where workspace_path like '%projects%' or last_failure_error like '%Permission denied%' or workspace_kind in ('dir','worktree');\" 2>&1",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 -line kanban.db \"select id,title,status,assignee,workspace_kind,workspace_path,consecutive_failures,last_failure_error from tasks where status in ('running','ready','todo','blocked','triage','review');\" 2>&1",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T10:19:36Z

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && sqlite3 kanban.db \"select id,task_id,event_type,substr(detail,1,400) from task_events where detail like '%Permission%' or detail like '%projects%' order by id desc limit 20;\" 2>&1; echo \"---runs---\"; sqlite3 kanban.db \".schema task_runs\" 2>&1; sqlite3 kanban.db \"select * from task_runs order by rowid desc limit 5;\" 2>&1 | cut -c1-500",
  "device": "user"
}
```

**Tool call: terminal**

```json
{
  "command": 
