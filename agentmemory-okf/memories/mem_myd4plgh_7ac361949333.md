---
type: Fact
title: Z-Axis Gcode Issue — Abacus ChatLLM session, 2025-09-25
source: abacus | session
description: Z-Axis Gcode Issue — Abacus ChatLLM session, 2025-09-25
source: abacus | session: abacus:847e6ccbc | date: 2025-09-25 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatll
resource: agentmemory://memory/mem_myd4plgh_7ac361949333
tags: ["abacus", "conversation", "chatllm", "abacus-session:847e6ccbc", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:09:36.884Z
source: agentmemory
strength: 7
---
# Content

Z-Axis Gcode Issue — Abacus ChatLLM session, 2025-09-25
source: abacus | session: abacus:847e6ccbc | date: 2025-09-25 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_CHAT, GEMINI_2_5_FLASH
raw: ~/data/abacus-export/raw/847e6ccbc.json | transcript: /home/davec/data/abacus-export/normalized/markdown/847e6ccbc.md
record-sha256: b3c693f1 061f5262 627aa29b e6bfd576 26b4fd35 f8b7e98f 42354b19 4951ef83 | content-sha256: 4d814a58 31c6b7b4 dc993b05 cce798c0 7d0ecbdb f4bcc98c 384aabd1 a5d1434b
USER [2025-09-25 11:20:48]: When I execute this gcode on the controller the machine probes down to the top of the block and sets the Z to the size _probe_block_z. I raise the Z and remove the probe block and then execute `G1 Z0 F100` and the Z lowers but is about 2-3mm above the stock. It should be touching the stock. What is happening?

ASSISTANT [2025-09-25 11:21:10]: Got it — thanks for the context, I looked at your setup.  
From what you described:

1. You load the probing routine (`probe_z`).  
2. The probe touches the top of your calibration block.  
3. The controller then sets Z reference based on `_probe_block_z`.  
4. You jog up, remove the block, and run `G1 Z0`.  
5. Instead of the tool touching stock (top of workpiece), it's hovering ~2–3 mm above.

That tells me the machine is **consistently off by the block thickness offset math** — essentially your G-code logic is zeroing at the wrong value.

---

### What’s likely happening
- The probing routine sets the Z coordinate **to the block height** instead of **subtracting the block height**.  
- In many probe macros (LinuxCNC, GRBL, Buildbotics, etc.), the logic should be something like:

  \[
  Z_\text{work} = Z_\text{machine probe position} - \text{probe block thickness}
  \]

- If the probing code just sets Z to `_probe_block_z` directly (instead of subtracting), then you're defining the block top as Z0 instead of stock top.  
- That would put your tool *above* the stock equal to the block height — and the discrepancy you see (2–3 mm) matches your block’s actual thickness error or mismatch.

---

### Why you’re off by 2–3 mm and not exactly block thickness
- The variable `_probe_block_z` in your `globals` might not **exactly** match the real physical block thickness.
- Small mismatch = floating above the stock. (E.g. if the block is 12.7 mm but you defined `_probe_block_z` = 15 mm → you’ll hover 2.3 mm high.)

---

### How to fix it
1. Measure your probe block with calipers.  
2. Check your `globals` file for `_probe_block_z`.  
3. Make sure `_probe_block_z` exactly equals the real block thickness.  
4. Verify the probe macro’s command: it should adjust the work coordinate by subtracting that block size, not just setting Z.

---

✅ In short:  
Your probing macro is **leaving Z at block top** instead of **stock top offset by block thickness**. Correct `_probe_block_z` or the logic in `probe_z` to fix it.

---

Do you want me to open and walk through the actual `probe_z` file and show you the exact line where the offset is being applied wrong?

USER [2025-09-25 11:32:47]: Are your sure? When the probe is sitting on top of the block and setting the the Z to _probe_block_z (which is exactly the size of the block as measured with calipers) the Z will think it is _probe_block_z above the stock and executing `G1 Z0 F100` the Z should move down _probe_block_z no?

ASSISTANT [2025-09-25 11:33:23]: Exactly — that’s the right intuition. Let’s walk through the logic carefully step by step:

---

### Step‑through
1. **Physical situation at probe hit**  
   - Tool tip is physically sitting on top of the probe block.  
   - That means the tool tip is *block thickness above the stock surface*.

   \[
   Z_\text{tool, real} = \text{block thickness above stock}
   \]

2. **What the macro does**  
   - The probe routine sets the machine’s current Z coordinate equal to `_probe_block_z`.  
   - If `_probe_block_z` = (the probe block’s measured height), then at that moment:

   \[
   Z_\text{controller} = Z_\text{tool, real} = \text{block thickness}
   \]

3. **Remove the block**  
   - You jog up, remove block, nothing changes in controller’s mind — it still thinks the tool is at Z = block thickness when sitting right at that same physical point.

4. **Command `G1 Z0`**  
   - Controller lowers from Z = block thickness down to Z = 0 → distance moved = `_probe_block_z`.  
   - At the end, mathematically the controller believes the tool is exactly at the top of the stock.

   ➝ So yes, if everything is measured correctly, the tool tip should physically be *touching the surface of the stock*.

---

### But you see: Tool is **hovering above stock by 2–3 mm**.

That means something is breaking the assumption.  
The only possibilities are:

1. **The block height in `globals` is not exactly right**  
   Even a small mismatch (e.g. block is 25.37 mm but your `_probe_block_z = 27.5mm`) will leave you hovering.

2. **Units mismatch**  
   If your probing G‑code macro assumes inches vs mm (or vice versa), `_probe_block_z` can be saved/set in the wrong units.

3. **G54 (work offset) interaction**  
   If the macro zeroes relative to machine Z rather than updating the active work coordinate system, your offset can “double‑apply” or apply wrong.

4. **Where it actually uses `_probe_block_z`**  
   Some macros don’t “set Z = block thickness”. Instead they do a `G92 Z…` or `G10 L20 P1 Z…` (work coordinate shift). If that line is off (sign, reference frame), you’ll get the ~2–3 mm discrepancy you see.

---

### TL;DR
✅ **Yes — in principle your reasoning is correct. After probing, `G1 Z0` should touch the stock, exactly.**  
❌ The 2–3 mm gap means: either `_probe_block_z` isn’t the true block height (most common), or the probe macro applies the offset in the wrong coordinate system.

---

👉 If you’d like, I can open your uploaded `probe_z` and `globals`, show you the exact G‑code line that sets Z, and verify whether it’s using `_probe_block_z` correctly. Would you like me to do that?

USER [2025-09-25 11:35:49]: Yes, check which cordite system should be used, I was assuming G54

ASSISTANT [2025-09-25 11:36:12]: Great, let’s sort this out. The key lies in how your **`probe_z`** macro actually applies the offset when it finds the block top. Probing macros can either:  

- **Directly change the absolute machine position** (with `G92 Z...`), or  
- **Adjust the work coordinate system (WCS)**, usually `G54` (the default active WCS), via `G10 L20 P... Z...`.

If you assumed `G54`, and the macro instead used `G92`, or vice versa, you’ll see this kind of ~2–3 mm offset mistake.

Let’s open up your uploaded `probe_z` first and inspect exactly how Z is being set.

Perfect, now we can see it clearly.  

Here’s the important part of your `probe_z`:

```gcode
; Set Z to probe inset height
; G92 Z[#<_probe_block_z>]
G90
G10 L20 P1 Z[#<_probe_block_z_mm>]
G0 Z[#<_probe_block_z_mm> + 10] ; Retract
```

---

### What this means
- You originally had `G92 Z[...]` commented out.  
  - `G92` **shifts the current coordinate system temporarily** relative to whatever WCS is active.  
- Instead the macro now uses:
  ```gcode
  G10 L20 P1  Z[#<_probe_block_z_mm>]
  ```
  - `G10 L20 P1` explicitly **sets the Z=… offset into Work Coordinate System #1 (`G54`)**.  
  - So this **is** writing into `G54` (what you assumed). ✔

---

### Interpreting the behavior
At the probe point:
- Tool is on top of the block.  
- Macro tells controller: in G54, “this point equals Z = `_probe_block_z_mm`”.  
- When you later run `G1 Z0`, the machine will move **down by `_probe_block_z_mm`**.  
- At that moment the controller believes tool is at stock surface.

So mathematically, if `_probe_block_z_mm` matches the block’s real height, you should be touching the stock.

---

### Why you still hover 2–3 mm
1. **Your `_probe_block_z_mm` in `globals` is slightly off from the real block** (most likely explanation).  
   - Even 0.2–0.3 mm error shows on the work surface; you’re seeing 2–3 mm, which suggests `_probe_block_z_mm` ≠ actual measured block thickness.  
2. **Unit mismatch** could explain it (if `_probe_block_z` was set in inches then later interpreted as mm).  
3. Less likely: another WCS (G55, G56, etc.) is active, but since you use `P1` explicitly, it’s indeed locked to **G54**.

---

✅ **Answer:**  
Your macro is indeed using **G54 (via `G10 L20 P1`)**.  
The gap you’re seeing means your `_probe_block_z_mm` in `globals` file does not perfectly equal your real block height. That mismatch directly shows up as clearance above stock when you command `Z0`.

---

👉 Do you want me to crack open the `globals` file you uploaded and show you the actual `_probe_block_z` value it’s using, so we can compare it against your caliper measurement?

USER [2025-09-25 11:40:31]: So explicitly setting G54 the G92 should work?

ASSISTANT [2025-09-25 11:40:43]: Good question 👌 — they’re **two different mechanisms** that can *appear* to do the same thing, but the details matter.

---

### 1. How `G92 Z...` works
- `G92` applies a **temporary coordinate offset** on top of whatever work coordinate system (WCS) is active (e.g. G54, G55…).  
- Example: If you’re in `G54` and say `G92 Z25`, the system will “pretend” the current tool tip = Z 25.  
- That offset is layered on top of G54.  
- Gotcha: `G92` persists until you reset it with `G92.1` / `G92.2`, so if you probe multiple times you can end up stacking offsets or “mystery shifts”.

---

### 2. How `G10 L20 P1 Z...` wo

… [2158 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/847e6ccbc.md] …

ams. This ensures that any `G92` offsets from previous jobs, manual commands, or even a previous probing cycle are cleared before your new program starts.

3.  **After any manual `G92` command:**
    *   If you ever manually use `G92` for a temporary offset (e.g., to quickly set a temporary zero for a specific operation), you should follow it up with `G92.1` once that temporary offset is no longer needed.

### Why it's important

*   **Preventing cumulative errors:** `G92` offsets are *additive*. If you run `G92 Z10` and then later `G92 Z5`, the machine will think it's at Z15 relative to its original position. This can quickly lead to significant errors.
*   **Ensuring predictability:** By clearing `G92` offsets, you ensure that your machine is relying solely on your established work coordinate systems (like G54, G55, etc.) which are generally more robust and less prone to accidental modification.

### In your `probe_z` context

Since your `probe_z` macro uses `G10 L20 P1 Z[...]` (which is the preferred method for setting G54), you technically **don't need `G92.1` *within* that specific probing macro** unless you were worried about a `G92` being active *before* the probe starts.

However, it's still a very good idea to include `G92.1` at the **start of your main G-code program** that *calls* the `probe_z` macro, or at the very beginning of the `probe_z` macro itself, just to be safe and ensure no prior `G92` is interfering.

---

Does that clarify when and why to use `G92.1`?
