---
type: file_write
title: Created markdown-to-pdf skill and updated skill index
description: skill_manage tool: write_file plus two patches on productivity-tools
resource: agentmemory://observation/obs_mw91nnka_094ecdc51a5d
tags: ["headless Chrome PDF", "Markdown to PDF", "skill management", "productivity-tools", "file_write"]
timestamp: 2026-11-09T09:13:43.687678+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 5
confidence: 1
---
# Summary

Created a new skill document explaining how to convert Markdown/HTML to a printable PDF using headless Chrome on macOS, including CSS styling, print flags, verification steps, and pitfalls like pandoc -c /dev/null stalling. Then patched the productivity-tools skill index to reference the new skill in both its description list and capability table. The skill is now registered but has minor authoring-convention warnings to fix.

## Facts
- Wrote references/markdown-to-pdf.md: a skill for producing clean PDFs from styled HTML using headless Chrome on macOS, no LaTeX or network needed.
- Key Chrome flags: --headless --disable-gpu --no-pdf-header-footer; output delivered to ~/Downloads via MEDIA: absolute paths, not /tmp.
- Patched productivity-tools skill index to add markdown-to-pdf entry and table row for handing the user a finished PDF report.
- Lint warnings: description is 189 chars (clipped at 60), and missing '## When to Use' section; both are advisory, not blockers.
- All 3 operations applied successfully; intermediate HTML should be kept for cheap reprints.

## Concepts
- headless Chrome PDF
- Markdown to PDF
- skill management
- productivity-tools

## Files
- `references/markdown-to-pdf.md`

_Importance: 5 · Confidence: 1_
