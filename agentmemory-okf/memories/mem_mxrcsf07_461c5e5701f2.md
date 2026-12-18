---
type: Fact
title: # Explain Agents tab sections

source: hermes
session_id: 20261213_230953_60fd68
description: # Explain Agents tab sections

source: hermes
session_id: 20261213_230953_60fd68
resource: hermes://session/20261213_230953_60fd68

# Conversation

- **Session ID:** `20261213_230953_60fd68`
- **Sourc
resource: agentmemory://memory/mem_mxrcsf07_461c5e5701f2
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-17T09:25:21.618Z
source: agentmemory
strength: 7
---
# Content

# Explain Agents tab sections

source: hermes
session_id: 20261213_230953_60fd68
resource: hermes://session/20261213_230953_60fd68

# Conversation

- **Session ID:** `20261213_230953_60fd68`
- **Source:** desktop
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T05:09:54Z
- **Ended:** 2026-12-16T16:47:06Z
- **Messages:** 179
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 367756 in / 43082 out
- **Est. cost:** $0.1241

---

### 👤 User — 2026-12-14T05:09:54Z

Explain the use of  "sections" in the Agents tab.

### 🤖 Assistant — 2026-12-14T05:09:58Z

**Tool call: search_files**

```json
{
  "limit": 60,
  "output_mode": "files_only",
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop",
  "pattern": "section",
  "target": "content"
}
```

**Tool call: search_files**

```json
{
  "limit": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop",
  "pattern": "*Agent*",
  "target": "files"
}
```

### 🤖 Assistant — 2026-12-14T05:10:02Z

**Tool call: search_files**

```json
{
  "context": 2,
  "limit": 80,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src",
  "pattern": "sections",
  "target": "content"
}
```

**Tool call: search_files**

```json
{
  "limit": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src",
  "pattern": "agents-tab*",
  "target": "files"
}
```

### 🤖 Assistant — 2026-12-14T05:10:06Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/user-sections.ts"
}
```

**Tool call: search_files**

```json
{
  "limit": 30,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots",
  "pattern": "*.tsx",
  "target": "files"
}
```

### 🤖 Assistant — 2026-12-14T05:10:10Z

**Tool call: search_files**

```json
{
  "context": 1,
  "limit": 60,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots",
  "pattern": "sections:\\s*\\{|newSection|unassigned:|headingTip|moveToSection|newTitle|renameTitle|namePlaceholder",
  "target": "content"
}
```

**Tool call: search_files**

```json
{
  "context": 3,
  "limit": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/roster-pane.tsx",
  "pattern": "Section|section",
  "target": "content"
}
```

### 🤖 Assistant — 2026-12-14T05:10:13Z

**Tool call: search_files**

```json
{
  "context": 4,
  "limit": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/roster-pane.tsx",
  "pattern": "groupRowsBySection|userSections\\.|section:|moveTo|removeFromSection",
  "target": "content"
}
```

**Tool call: search_files**

```json
{
  "context": 3,
  "limit": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/bot-row.tsx",
  "pattern": "moveTo|section",
  "target": "content"
}
```

### 🤖 Assistant — 2026-12-14T05:10:16Z

**Tool call: search_files**

```json
{
  "context": 6,
  "limit": 30,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots",
  "pattern": "groupRowsBySection\\(",
  "target": "content"
}
```

**Tool call: read_file**

```json
{
  "limit": 120,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/user-sections-ui.tsx"
}
```

### 🤖 Assistant — 2026-12-14T05:10:21Z

**Tool call: read_file**

```json
{
  "limit": 100,
  "offset": 40,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/roster-pane-sections.tsx"
}
```

**Tool call: read_file**

```json
{
  "limit": 230,
  "offset": 120,
  "path": "/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/user-sections-ui.tsx"
}
```

### 🤖 Assistant — 2026-12-14T05:10:29Z

**Sections = your own folders for the roster.** They're the second grouping axis in the Agents tab, and they answer a different question from the automatic ones.

**Two axes, composed**
- The existing headings are *automatic*: one per gateway connection plus the group-chat bucket. They answer "where does this bot run."
- User sections are *yours*: named folders you make ("Clients", "Workforce") to file bots and group chats the way yo
