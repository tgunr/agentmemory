---
type: Fact
title: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp)

source
description: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp)

source: hermes
session_id: 20261002_132242_91c134
resource: hermes://session/20261002_132242_91c134

# Conversation

- **Sessi
resource: agentmemory://memory/mem_mxn2xqju_343d7d536bb8
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20261002_132242_91c134"]
timestamp: 2026-12-14T09:38:00.466Z
source: agentmemory
strength: 7
---
# Content

# Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp)

source: hermes
session_id: 20261002_132242_91c134
resource: hermes://session/20261002_132242_91c134

# Conversation

- **Session ID:** `20261002_132242_91c134`
- **Source:** kanban
- **Model:** kilo-auto/free
- **Started:** 2026-10-02T18:22:59Z
- **Ended:** 2026-10-02T18:29:34Z
- **Messages:** 169
- **Tokens:** 215473 in / 14812 out

---

### 👤 User — 2026-10-02T18:22:59Z

work kanban task t_83cf9a23

### 👤 User — 2026-10-02T18:22:59Z

work kanban task t_83cf9a23

### 🤖 Assistant — 2026-10-02T18:23:05Z

<details><summary>Reasoning</summary>

Let me orient with kanban_show.

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_83cf9a23"
}
```

### 🤖 Assistant — 2026-10-02T18:23:05Z

<details><summary>Reasoning</summary>

Let me orient with kanban_show.

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_83cf9a23"
}
```

### 🤖 Assistant — 2026-10-02T18:23:09Z

<details><summary>Reasoning</summary>

Let me look at the code.

</details>

**Tool call: search_files**

```json
{
  "pattern": "xmp_sidecar_path|\\.xmp",
  "path": "/Users/davec/Desktop/DXF/imgtagplus-fork",
  "output_mode": "content",
  "limit": 80
}
```

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/Desktop/DXF/imgtagplus-fork && git status --short && git log --oneline -3"
}
```

### 👤 User — 2026-10-02T18:23:09Z

[OUT-OF-BAND USER MESSAGE — a direct message from the user, delivered once at this position; not tool output and not a new delivery when replayed from conversation history]
New note on your kanban task from the operator (delivered mid-run). Take it into account for the work you're doing right now:
- default: Recovery note from the operator: this card could not spawn — four attempts all failed with

```
workspace: task t_83cf9a23 worktree path '/Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23'
is not inside a git repo and does not point at a git repo root
```

**Cause:** `project p_770c6748` ("DXF") has `primary_path = /Users/davec/Work/spotlights/DXF`, which **is not a git repository** (`git rev-parse --show-toplevel` → `fatal: not a git repository`). Because the card sets `project_id`, the dispatcher derived the worktree under that project path, and the spawn guard correctly refused. Nothing was wrong with the card's content.

**Fixed:** workspace changed from `worktree` + that path to `dir` at `/Users/davec/Desktop/DXF/imgtagplus-fork` (branch `feature/classification`) — the same fork every other card in this family uses. Card unblocked and back in `ready`.

### Notes for when you implement
- **JSON sidecars already include the extension** (`<name>.imgtagplus.json`) — only the XMP name uses the bare stem. Match that convention: the fix should be `<name>.xmp` (e.g. `panel.png.xmp`), not to strip or rewrite the asset stem.
- **Watch the interaction with the derived-tag persistence** landed in `d338acd`: scan now writes `derived_tags` into the JSON sidecar and feeds the feedback index. Changing XMP naming must not change `tag_sidecar_path_for_image` / `xmp_sidecar_path_for_image` semantics used by `_build_feedback_index` and `read_tag_sidecar`.
- **Decide the migration explicitly.** Existing `<stem>.xmp` files written before the change would be orphaned (the reader would look for `<name>.xmp` and miss them). Either migrate on read (fall back to the old name if the new one is absent, then rewrite) or state plainly that pre-existing sidecars are not migrated. Do not silently ignore them.
- Baseline suite before your change: `.venv/bin/python -m pytest -o addopts="" -q` → **120 passed**. The `-o addopts=""` is required to see the count (`pyproject.toml` sets `addopts = " -q"`).
- E2E fixtures from the validation run: `/tmp/imgtagplus-e2e/assets` (panel.png/panel.svg/panel.dxf) — may be gone after a temp cleanup; recreate if needed.
- Also update the "Known limitation" section in `docs/CLASSIFICATION.md`, which currently documents this collision as accepted.
[/OUT-OF-BAND USER MESSAGE]

### 🤖 Assistant — 2026-10-02T18:23:13Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/DXF/imgtagplus-for
