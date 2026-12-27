---
type: FileRead
title: Read TUI gateway submit and clipboard prompt methods
description: Read methods_prompt.py lines 660-789; output truncated after partial clipboard.paste handler.
resource: agentmemory://observation/obs_mun2mtsb_07ccfd31c993
tags: ["TUI gateway prompt methods", "session submit handling", "compute-host fallback", "turn isolation", "rewind consent", "clipboard paste", "Python daemon thread", "fileread"]
timestamp: 2026-09-29T19:30:26.505384+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

The read exposed the TUI gateway's prompt submission path, including isolated compute-host dispatch, consent-sensitive rewind handling, session row persistence, and agent build/thread startup. It also began the clipboard.paste handler. This matters because the comments document a destructive transcript-replacement risk tied to missing rewind consent.

## Facts
- Read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py with offset 660 and limit 130; returned content ends truncated in the clipboard.paste handler.
- Submit flow calls _lock_in_submit_turn(rid, sid, session, text, params, has_truncation, requested_rebind_ids, hosted_task, display_kind), returning err and survivor_fields; an err is returned immediately.
- When turn_isolation is true, it logs that isolated compute turns have no author yet, calls _submit_prompt_to_compute_host with display_kind/display_metadata, and on success merges survivor_fields into isolated_response["result"] and returns it.
- If compute-host dispatch fails, it logs a fallback warning and relies on inline execution; comments warn that an ordinal/id alone is not consent and a leftover ordinal in an ordinary submit can look like a real rewind and trigger destructive replace_messages() (issue #80763: 296 to 52 messages, 244 durable rows gone).
- The code states rewind/edit/regenerate consent must be explicit by the client, is checked before target resolution, and an unconfirmed leaked-state request must refuse with 4029 before a durable transcript read or heal-stamping live history dicts.
- After fallback, it calls _persist_session_row_for_submit; captures session["_submit_user_row"], copies an integer _row_id into survivor_fields["user_row_id"], restarts a completed failed agent build via _restart_completed_failed_agent_build or starts _start_agent_build, then starts a daemon thread for _run_after_agent_ready and stores it as session["_run_thread"].
- It returns _ok(rid, {"status": "streaming", **survivor_fields}).
- The clipboard.paste method uses _sess_building, lazily imports has_clipboard_image and save_clipboard_image from hermes_cli.clipboard, maps import failure to error 5027 "clipboard unavailable: {e}", increments image_counter, creates _session_images_dir(session), and names files clip_YYYYMMDD_HHMMSS_image_counter.png; it uses save-first rather than a has_image precheck and decrements the counter on save failure.

## Concepts
- TUI gateway prompt methods
- session submit handling
- compute-host fallback
- turn isolation
- rewind consent
- clipboard paste
- Python daemon thread

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 2 · Confidence: 1_
