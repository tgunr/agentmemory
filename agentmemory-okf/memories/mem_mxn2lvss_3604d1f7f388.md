---
type: Fact
title: # Fixing Project Creation In Personal Profile

source: hermes
session_id: 202606
description: # Fixing Project Creation In Personal Profile

source: hermes
session_id: 20260630_125151_436cc7
resource: hermes://session/20260630_125151_436cc7

# Conversation

- **Session ID:** `20260630_125151_4
resource: agentmemory://memory/mem_mxn2lvss_3604d1f7f388
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:48.191Z
source: agentmemory
strength: 7
---
# Content

# Fixing Project Creation In Personal Profile

source: hermes
session_id: 20260630_125151_436cc7
resource: hermes://session/20260630_125151_436cc7

# Conversation

- **Session ID:** `20260630_125151_436cc7`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-30T17:51:55Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 22
- **CWD:** `/Volumes/davec`
- **Tokens:** 60 in / 3763 out
- **Est. cost:** $0.0458

---

### 👤 User — 2026-06-30T17:51:56Z

The profile "personal" doesnt see to know how to create a project as we have configured in Hermes

### 🤖 Assistant — 2026-06-30T17:59:09Z

<details><summary>Reasoning</summary>

The user is saying that a profile called "personal" doesn't seem to know how to create a project as they have configured in Hermes. Let me first understand the context:

1. They have a "projects" skill that's referenced in the available skills
2. There's a profile system in Hermes
3. The "personal" profile might not have the right skills/memories

Let me check a few things:
- What profiles exist
- What the projects skill says
- What the "personal" profile has configured

Let me look at the current profile setup and the projects skill.


</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/profiles/ && echo \"---\" && ls ~/.hermes/profiles/personal/ 2>/dev/null || echo \"personal profile dir not found\""
}
```

### 🤖 Assistant — 2026-06-30T17:59:09Z

<details><summary>Reasoning</summary>

The "personal" profile exists. Let me check what skills it has and what its MEMORY.md / SOUL.md look like to understand why it doesn't know about the projects skill.

</details>

**Tool call: terminal**

```json
{
  "command": "echo \"=== PERSONAL SKILLS ===\" && ls -la ~/.hermes/profiles/personal/skills/ 2>/dev/null || echo \"no skills dir\" && echo \"\" && echo \"=== PERSONAL MEMORY ===\" && cat ~/.hermes/profiles/personal/memories/MEMORY.md 2>/dev/null || echo \"no MEMORY.md\" && echo \"\" && echo \"=== PERSONAL SOUL ===\" && cat ~/.hermes/profiles/personal/SOUL.md 2>/dev/null || echo \"no SOUL.md\""
}
```

**Tool call: terminal**

```json
{
  "command": "echo \"=== DEFAULT PROFILE SKILLS ===\" && ls -la ~/.hermes/skills/ 2>/dev/null && echo \"\" && echo \"=== PERSONAL projects.yaml ===\" && cat ~/.hermes/profiles/personal/projects.yaml 2>/dev/null || echo \"no projects.yaml\" && echo \"\" && echo \"=== DEFAULT projects.yaml ===\" && cat ~/.hermes/projects.yaml 2>/dev/null | head -30 || echo \"no default projects.yaml\""
}
```

### 🤖 Assistant — 2026-06-30T17:59:09Z

<details><summary>Reasoning</summary>

Now I see the issue. Let me check if the "personal" profile has the `projects` skill specifically:

</details>

**Tool call: terminal**

```json
{
  "command": "echo \"=== PERSONAL productivity skills ===\" && ls ~/.hermes/profiles/personal/skills/productivity/ 2>/dev/null && echo \"\" && echo \"=== DEFAULT productivity skills ===\" && ls ~/.hermes/skills/productivity/ 2>/dev/null && echo \"\" && echo \"=== PERSONAL config.yaml ===\" && cat ~/.hermes/profiles/personal/config.yaml 2>/dev/null"
}
```

### 🤖 Assistant — 2026-06-30T17:59:09Z

<details><summary>Reasoning</summary>

Now I can see the issue clearly. The "personal" profile has its own skills directory at `~/.hermes/profiles/personal/skills/`, but it does NOT have the `projects` skill in its productivity directory. The default profile (`~/.hermes/skills/productivity/`) has `projects`, but the personal profile's skills were likely set up independently and don't include the custom skills that were created for the default profile.

The personal profile has its own bundled skills (airtable, google-workspace, maps, etc.) but is missing custom skills like `projects` that were created in the default profile.

The solution is to either:
1. Symlink or copy the projects skill into the personal profile's skills directory


2. Use `skills.external_dirs` in the personal profile's config to point to the default profile's skills
3. Copy the skill over

I'm also noticing that the personal profile has quick commands config
