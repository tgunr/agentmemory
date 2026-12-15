---
type: Fact
title: # compare the different HERMES plugins for memory…

source: hermes
session_id: l
description: # compare the different HERMES plugins for memory…

source: hermes
session_id: local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2
resource: hermes://session/local-d0c9450d1b3b66150
resource: agentmemory://memory/mem_mwunp6vy_a282d0e0fcfe
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-11-27T13:24:01.236Z
source: agentmemory
strength: 7
---
# Content

# compare the different HERMES plugins for memory…

source: hermes
session_id: local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2
resource: hermes://session/local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2

# Conversation

- **Session ID:** `local-d0c9450d1b3b66150fe9b614331f5f3f1a37da50e9e9eb5bf3ab7172c886f6a2`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-11-23T14:23:51Z
- **Messages:** 142
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 471139 in / 37255 out

---

### 👤 User — 2026-11-23T14:23:51Z

compare the different HERMES plugins for memory compared to agentmemorywhat are the pros and cons and which one is the most effective and useful?

### 👤 User — 2026-11-23T14:23:51Z

compare the different HERMES plugins for memory compared to agentmemorywhat are the pros and cons and which one is the most effective and useful?

### 🤖 Assistant — 2026-11-23T14:23:56Z

<details><summary>Reasoning</summary>

The user is asking me to compare HERMES plugins for memory compared to "agentmemory". Let me understand what they're asking:

1. Different HERMES plugins for memory - I need to find what memory-related plugins exist in the Hermes ecosystem
2. Compare them to "agentmemory" (which appears to be an MCP-based memory system)
3. Pros and cons of each
4. Which is most effective/useful

Let me first search the codebase to understand what memory plugins exist in Hermes. Let me look at the repo structure and search for memory-related plugins.

Let me start by exploring the repository structure and searching for memory plugins.

</details>

**Tool call: search_files**

```json
{
  "pattern": "memory",
  "path": "/Users/davec/.hermes",
  "file_glob": "*.yaml",
  "limit": 30
}
```

**Tool call: search_files**

```json
{
  "pattern": "agentmemory",
  "path": "/Users/davec/.hermes",
  "limit": 40
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes"
}
```

### 🤖 Assistant — 2026-11-23T14:24:02Z

<details><summary>Reasoning</summary>

I can see there are memory-related plugins configured in config.yaml. Let me look at the config.yaml around lines 489-520 (agentmemory and basic-memory), and the plugins directory to find memory plugins. Let me also look at the `memories` directory and the `desktop-plugins` directory.

Let me batch these reads.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/config.yaml",
  "offset": 480,
  "limit": 60
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/config.yaml",
  "offset": 638,
  "limit": 20
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/config.yaml",
  "offset": 875,
  "limit": 40
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes/plugins /Users/davec/.hermes/desktop-plugins /Users/davec/.hermes/memories"
}
```

### 🤖 Assistant — 2026-11-23T14:24:09Z

<details><summary>Reasoning</summary>

Now I can see the memory-related plugins:

1. **Built-in memory** (`memory:` config section, `provider: builtin`) - Hermes's built-in memory system with `memory_char_limit`, `user_profile_enabled`, etc.
2. **agentmemory** MCP server (`mcp_servers.agentmemory`) - external MCP server at `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`, enabled: true
3. **basic-memory** MCP server (`mcp_servers.basic-memory`) - at `/Users/davec/.local/bin/basic-memory`, enabled: false
4. **agentmemory_observer** plugin (`plugins/agentmemory_observer`) - enabled in the `enabled:` list
5. **memory-wiki** plugin (`plugins/memory-wiki`) - enabled in the `enabled:` list
6. **fast-jev** plugin (`plugins/fast-jev`) - compaction engine, in plugins dir but not in enabled list

Let me look at each of these to understand them better. Let me read:
- The agentmemory_observer plugin
- The memory-wiki plugin
- The fast-jev plugin
- The built-in memory config section more (lines 288, 380, 407, 434, 759, 783, 817)

Let me also check the skills for hermes-memory, hermes-config-audit, hermes-session-hygiene, etc.

Let me batch reading these plugin files and the config sections.

</details>

**Tool call: read_file**

```json
{
  "limit": 60,
  "offset": 1,
  "path": "/Users/davec/.hermes/pl
