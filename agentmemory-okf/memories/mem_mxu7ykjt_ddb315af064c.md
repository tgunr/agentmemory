---
type: Fact
title: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #2

sou
description: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #2

source: hermes
session_id: 20261002_133444_3001e0
resource: hermes://session/20261002_133444_3001e0

# Conversation

- **Se
resource: agentmemory://memory/mem_mxu7ykjt_ddb315af064c
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20261002_133444_3001e0"]
timestamp: 2026-12-19T09:56:31.749Z
source: agentmemory
strength: 7
---
# Content

# Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #2

source: hermes
session_id: 20261002_133444_3001e0
resource: hermes://session/20261002_133444_3001e0

# Conversation

- **Session ID:** `20261002_133444_3001e0`
- **Source:** kanban
- **Model:** kilo-auto/free
- **Started:** 2026-10-02T18:35:00Z
- **Ended:** 2026-10-02T18:35:40Z
- **Messages:** 10
- **Tokens:** 38046 in / 1074 out

---

### 👤 User — 2026-10-02T18:35:00Z

work kanban task t_83cf9a23

### 🤖 Assistant — 2026-10-02T18:35:07Z

<details><summary>Reasoning</summary>

The user wants me to work on kanban task t_83cf9a23. Let me start by orienting myself with the task.

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_83cf9a23"
}
```

### 🤖 Assistant — 2026-10-02T18:35:14Z

<details><summary>Reasoning</summary>

Let me orient myself. The task is to fix XMP sidecar stem collision in `imgtagplus/metadata.py`. The XMP sidecar is named from the stem only (`<stem>.xmp`), so panel.png, panel.svg, panel.dxf all share panel.xmp. The fix: name the XMP sidecar from the full filename (`<name>.xmp`, e.g. panel.png.xmp), matching the JSON sidecar convention.

Notes:
1. JSON sidecars use `<name>.imgtagplus.json` — keep extension. XMP should be `<name>.xmp` (e.g. panel.png.xmp). Watch interaction with derived-tag persistence (d338acd): must not change `tag_sidecar_path_for_image` / `xmp_sidecar_path_for_image` semantics used by `_build_feedback_index` and `read_tag_sidecar`. Decide migration explicitly: fall back to old name on read if new one absent, then rewrite — or state plainly not migrated. Don't silently ignore. Baseline: `.venv/bin/python -m pytest -o addopts="" -q` → 120 passed. Update docs/CLASSIFICATION.md "Known limitation" section.

Let me start by looking at the workspace and the relevant files. I'll batch independent reads: metadata.py, docs/CLASSIFICATION.md, and search for xmp_sidecar_path_for_image usage. Also run the baseline test suite.

Let me begin.

</details>

**Tool call: terminal**

```json
{
  "command": "git status --short && git log --oneline -3 && git branch --show-current",
  "workdir": "/Users/davec/Desktop/DXF/imgtagplus-fork"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py"
}
```

**Tool call: search_files**

```json
{
  "path": "/Users/davec/Desktop/DXF/imgtagplus-fork",
  "pattern": "xmp_sidecar_path_for_image|tag_sidecar_path_for_image"
}
```

### 🤖 Assistant — 2026-10-02T18:35:27Z

<details><summary>Reasoning</summary>

Interesting — the working tree already has modifications to `imgtagplus/metadata.py`, `tests/test_metadata.py`, and `docs/CLASSIFICATION.md`. These are modified (M) in git status. This looks like a previous attempt's partial work (run 74 was rate-limited mid-work — pid 71232 exited rate-limited). The file content I read shows the fix appears ALREADY implemented: `_canonical_xmp_path` uses `image_path.name` + `.xmp`, there's `_legacy_xmp_path`, `resolve_xmp_path` with fallback, migration in `write_xmp`.

Wait — but the docstring says "Sidecars are named after the *full* asset filename" and there's migration logic. So run 74 (the rate-limited attempt) apparently wrote the fix before being killed. The current uncommitted working tree state contains the implementation.

Let me check:
1. What the diff looks like (git diff) to see what's changed vs HEAD
2. Whether tests pass
3. Whether docs/CLASSIFICATION.md is updated

Also note the baseline comment said "120 passed" — the parent task said 113 passed. Let me run the test suite to verify current state.

Also I should check whether `sidecar_path_for_image` is still exported/used elsewhere (server code?). Let me search for usages of `write_xmp`, `read_xmp_tags`, `sidecar_path_for_image` across the codebase.

Let me look at the diff first.

</details>

**Tool call: terminal**

```json
{
  "command": "git diff --stat && git diff imgtagplus/metadata.py | head -100",
  "workdir": "/Users/davec/Desktop/DXF/imgtagplus-fork"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -rn \"sidecar_path_for_image\\|write_xmp\\|read_xmp_tags\\|resolve_xmp_path\"
