---
type: Fact
title: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #3

sou
description: # Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #3

source: hermes
session_id: 20261002_134144_82615e
resource: hermes://session/20261002_134144_82615e

# Conversation

- **Se
resource: agentmemory://memory/mem_mxn2gu8h_3a3643da28f6
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20261002_134144_82615e"]
timestamp: 2026-12-14T09:38:07.914Z
source: agentmemory
strength: 7
---
# Content

# Fix XMP sidecar stem collision (panel.png/svg/dxf share one panel.xmp) #3

source: hermes
session_id: 20261002_134144_82615e
resource: hermes://session/20261002_134144_82615e

# Conversation

- **Session ID:** `20261002_134144_82615e`
- **Source:** kanban
- **Model:** kilo-auto/free
- **Started:** 2026-10-02T18:42:01Z
- **Ended:** 2026-10-02T18:47:01Z
- **Messages:** 155
- **Tokens:** 100845 in / 12424 out

---

### 👤 User — 2026-10-02T18:42:01Z

work kanban task t_83cf9a23

### 👤 User — 2026-10-02T18:42:01Z

work kanban task t_83cf9a23

### 🤖 Assistant — 2026-10-02T18:42:05Z

<details><summary>Reasoning</summary>

Let me start by orienting with kanban_show.

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_83cf9a23"
}
```

### 🤖 Assistant — 2026-10-02T18:42:05Z

<details><summary>Reasoning</summary>

Let me start by orienting with kanban_show.

</details>

**Tool call: kanban_show**

```json
{
  "task_id": "t_83cf9a23"
}
```

### 🤖 Assistant — 2026-10-02T18:42:07Z

<details><summary>Reasoning</summary>

Let me look at the code.

</details>

**Tool call: search_files**

```json
{
  "pattern": "xmp_sidecar_path_for_image|tag_sidecar_path_for_image",
  "output_mode": "content"
}
```

### 🤖 Assistant — 2026-10-02T18:42:10Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py",
  "offset": 250,
  "limit": 180
}
```

### 🤖 Assistant — 2026-10-02T18:42:12Z

<details><summary>Reasoning</summary>

Now find XMP sidecar code.

</details>

**Tool call: search_files**

```json
{
  "output_mode": "content",
  "pattern": "\\.xmp|xmp",
  "path": "/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus",
  "limit": 80
}
```

### 🤖 Assistant — 2026-10-02T18:42:15Z

<details><summary>Reasoning</summary>

Interesting — the fix appears to already be largely implemented in metadata.py. Let me check git status/diff — the workspace snapshot said 3 modified files. Maybe a previous attempt (run 74/75) already made the changes before rate limiting. Let me check git status and diff.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/Desktop/DXF/imgtagplus-fork && git status --short && echo \"--- DIFF STAT ---\" && git diff --stat && echo \"--- LOG ---\" && git log --oneline -3"
}
```

### 🤖 Assistant — 2026-10-02T18:42:17Z

<details><summary>Reasoning</summary>

Uncommitted work from a prior rate-limited attempt. Let me review the full diff.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/Desktop/DXF/imgtagplus-fork && git diff"
}
```

### 🤖 Assistant — 2026-10-02T18:42:26Z

<details><summary>Reasoning</summary>

The diff looks like a complete prior implementation. But there's a nuance: the `sample_image` fixture — what is it? If sample_image is `sample.jpg`, then `sample_image.with_suffix(".xmp")` = `sample.xmp` = legacy path. Good.

However, `test_sidecar_path_for_image_defaults_to_image_directory` changed assertion to `sample.jpg.xmp`. Good.

One issue: the legacy test uses `sample_image.with_suffix(".xmp")` which for `sample.jpg` gives `sample.xmp` — correct legacy path. But for a `sample` extensionless... not relevant.

Now I need to verify: does the migration-on-write branch have a bug? Look at the write_xmp logic:

```python
existing_tags: set[str] = set()
if not overwrite and xmp_path.exists():
    existing_tags = _read_existing_tags(xmp_path)
elif legacy_path is not None and legacy_path.exists():
    ...
```

If `overwrite=True` and legacy exists → the `elif` triggers and legacy tags get adopted! Wait: `if not overwrite and xmp_path.exists()` is False when overwrite=True, so the elif is evaluated: legacy exists → existing_tags = legacy_tags. But the test `test_write_xmp_overwrite_does_not_adopt_legacy_tags` asserts `_read_existing_tags(xmp_path) == {"fresh"}` after overwrite=True. That test would FAIL given the current code... unless the elif is guarded.

Look carefully at the diff:
```
+    elif legacy_path is not None and legacy_path.exists():
+        # Migration: adopt the legacy sidecar's keywords on this write.
```
Yes, that's the `elif` of `if not overwrite and xmp_path.exists():`. S
