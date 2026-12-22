---
type: FileRead
title: Read productivity-tools skill: Markdown/HTML to PDF recipe
description: references/markdown-to-pdf.md, macOS PDF deliverable workflow
resource: agentmemory://observation/obs_mw91rqxt_9e22c0fd04a6
tags: ["Markdown/HTML to PDF", "headless Chrome print-to-pdf", "HTML/CSS document styling", "pandoc PDF engine requirement", "macOS document deliverable", "fileread"]
timestamp: 2026-11-09T09:16:54.686003+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 4
confidence: 1
---
# Summary

A skill reference doc documents a dependency-light macOS workflow for producing polished PDFs from Markdown/HTML using inline CSS plus headless Chrome, with pitfalls about pandoc's missing PDF engine and stylesheet device paths. It matters because it gives a reusable recipe for handing users finished documents without LaTeX or network access.

## Facts
- Skill name is productivity-tools; reference file is references/markdown-to-pdf.md.
- Recipe: write styled HTML directly with inline CSS (e.g. @page margin 0.9in; body font 11.5pt, line-height 1.5, max-width 46em; h2 13pt with bottom border; tables collapsed with 1px #ccc borders; .box for key paragraph) then print to PDF with headless Chrome at /Applications/Google Chrome.app/Contents/MacOS/Google Chrome using --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=/Users/<user>/Downloads/Doc_Name.pdf /tmp/doc.html.
- --no-pdf-header-footer prevents Chrome from stamping file URL and page numbers; success prints "N bytes written to file …"; "CVDisplayLinkCreateWithCGDisplay failed" lines are harmless headless noise.
- Verify PDF text layer by read_file on the resulting PDF and check figures, names, dates; deliver with MEDIA: absolute paths because sandbox:/ links are inert in Hermes; keep durable copy in ~/Downloads, not /tmp (pruned).
- Pitfalls: "pandoc -c /dev/null" stalls (device path stylesheet); pandoc cannot emit PDF without a PDF engine (pdflatex/wkhtmltopdf), so convert to HTML and print with Chrome instead; keep intermediate HTML for cheap reprint; for long docs H2-per-page reads better than H3 walls, and one table beats three paragraphs for field/value or tiered-option content.

## Concepts
- Markdown/HTML to PDF
- headless Chrome print-to-pdf
- HTML/CSS document styling
- pandoc PDF engine requirement
- macOS document deliverable

## Files
- `references/markdown-to-pdf.md`

_Importance: 4 · Confidence: 1_
