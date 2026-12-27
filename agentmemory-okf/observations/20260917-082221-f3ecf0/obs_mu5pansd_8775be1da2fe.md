---
type: CommandRun
title: PDF conversion tools wkhtmltopdf and weasyprint not found
description: System check for HTML-to-PDF rendering tools returned empty
resource: agentmemory://observation/obs_mu5pansd_8775be1da2fe
tags: ["HTML to PDF conversion", "wkhtmltopdf", "weasyprint", "commandrun"]
timestamp: 2026-09-17T15:44:58.858323+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

A terminal command verified the availability of wkhtmltopdf and weasyprint for HTML-to-PDF conversion. Neither binary was found in PATH or standard install locations, and the Python weasyprint module could not be imported. PDF generation via these tools is not possible on the current system without installation.

## Facts
- Command checked for wkhtmltopdf binary in PATH and at /usr/local/bin and /opt/homebrew/bin
- Python import test for weasyprint produced no output, indicating module is not installed
- All checks returned empty output with exit code 0, confirming neither tool is available

## Concepts
- HTML to PDF conversion
- wkhtmltopdf
- weasyprint

_Importance: 3 · Confidence: 1_
