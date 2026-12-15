---
type: Fact
title: # Redmine Project And Category Creation

source: hermes
session_id: 20260702_114
description: # Redmine Project And Category Creation

source: hermes
session_id: 20260702_114134_5b31b5
resource: hermes://session/20260702_114134_5b31b5

# Conversation

- **Session ID:** `20260702_114134_5b31b5`
resource: agentmemory://memory/mem_mxn2m89f_b701c77ec46a
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:29:02.878Z
source: agentmemory
strength: 7
---
# Content

# Redmine Project And Category Creation

source: hermes
session_id: 20260702_114134_5b31b5
resource: hermes://session/20260702_114134_5b31b5

# Conversation

- **Session ID:** `20260702_114134_5b31b5`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-02T16:41:36Z
- **Ended:** 2026-07-02T16:47:57Z
- **Messages:** 30
- **CWD:** `/Volumes/davec`
- **Tokens:** 84 in / 3001 out
- **Est. cost:** $0.0271

---

### 👤 User — 2026-07-02T16:41:36Z

Create a new project "Lettering" category  cnc

### 🤖 Assistant — 2026-07-02T16:41:42Z

<details><summary>Reasoning</summary>

The user wants to create a new project called "Lettering" in the "cnc" category. Let me check if there's a relevant tool or skill for project management.

Looking at the available tools, I see there's a `todo` tool for task management, but that's session-scoped. Let me search for project-related tools.

</details>

**Tool call: tool_search**

```json
{
  "query": "create project category",
  "limit": 5
}
```

### 🤖 Assistant — 2026-07-02T16:41:46Z

<details><summary>Reasoning</summary>

The user wants to create a new project called "Lettering" in the "cnc" category. Let me look at the `mcp_mcp_router_createProject` tool to understand its parameters.


</details>

**Tool call: tool_describe**

```json
{
  "name": "mcp_mcp_router_createProject"
}
```

### 🤖 Assistant — 2026-07-02T16:41:53Z

<details><summary>Reasoning</summary>

Hmm, the schema says `custom_field_values` allows `additionalProperties` with description "value: string? | string[]". Let me try wrapping the category ID in `custom_field_values`. The Redmine custom field for category might need to be set this way. Alternatively, let me first check what custom fields exist.

Actually, the issue was the schema had `additionalProperties: false` on the `project` object for the first attempt. Wait, looking more carefully:

The `project` object has `"additionalProperties": false` in the schema that the tool returned. But Redmine itself accepts `custom_field_values` — the MCP tool's schema might be overly restrictive.

</details>

**Tool call: tool_call**

```json
{
  "name": "mcp_mcp_router_createProject",
  "arguments": {
    "pathParams": {
      "format": "json"
    },
    "bodyParams": {
      "project": {
        "name": "Lettering",
        "identifier": "lettering",
        "description": "CNC lettering projects",
        "is_public": true,
        "inherit_members": false,
        "enabled_module_names": [
          "issue_tracking",
          "time_tracking",
          "wiki",
          "files"
        ],
        "tracker_ids": [
          1,
          2,
          3
        ]
      }
    }
  }
}
```

### 🤖 Assistant — 2026-07-02T16:42:13Z

<details><summary>Reasoning</summary>

The API returned a 401 unauthorized. Let me check if I can use the Redmine MCP tool instead, since the user stores things via MCP Router which is a proxy for Redmine. Let me try a different approach - maybe I need to authenticate first.

Wait, the result says 401. Let me look for an alternative tool. The user mentions Redmine in their memory. Let me try finding a Redmine-specific tool or check if there's an authentication issue.

Actually, looking at the memory: "For MCP server tools go thru mcp-router MCP server which is a proxy for other MCP servers." and "Prefers using the `mcp-router` MCP tool (via MCP Router app) for external service queries like Redmine, rather than attempting local CLI commands or generic web searches."

The 401 means unauthorized access. The MCP Router might need the Redmine API key configured. Let me check if there are other ways to create the project, or if there's a Redmine-specific MCP tool.

Actually, wait - the user said "Create a new project 'Lettering' category cnc". This might be about creating a category in an existing project, not a whole new project. Let me re-read: "Create a new project 'Lettering' category cnc" - hmm, this could mean:
1. Create a new project called "Lettering" in category "cnc"
2. Create a new issue category "Lettering" in project "cnc"

Given the phrasing "new project 'Lettering' category cnc",
