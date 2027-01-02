---
type: Fact
title: M3 M4 with J-Tech Laser — Abacus ChatLLM session, 2026-02-05
source: abacus | se
description: M3 M4 with J-Tech Laser — Abacus ChatLLM session, 2026-02-05
source: abacus | session: abacus:bf8b19eee | date: 2026-02-05 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: ch
resource: agentmemory://memory/mem_myd52adc_4fbea1316804
tags: ["abacus", "conversation", "chatllm", "abacus-session:bf8b19eee", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:19:30.751Z
source: agentmemory
strength: 7
---
# Content

M3 M4 with J-Tech Laser — Abacus ChatLLM session, 2026-02-05
source: abacus | session: abacus:bf8b19eee | date: 2026-02-05 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/bf8b19eee.json | transcript: /home/davec/data/abacus-export/normalized/markdown/bf8b19eee.md
record-sha256: 7ef9855b 97fca032 8b181c6d 60c4475b 6f2717c2 baebbae4 6244dbf4 9a12c184 | content-sha256: 336f43e1 cf3734b7 65fbeb43 4469288d 3a4fced4 a18aae7a 72e4c230 62ba5a13
USER [2026-02-05 19:07:06]: How does M3 and M4 work with the J-Tech 64 watt laser and Redline controller?

ASSISTANT [2026-02-05 19:07:31]: With a J-Tech 64W module and a Redline-style controller, `M3` and `M4` determine **how the laser power is applied in relation to motion**. The exact behavior depends on firmware (Grbl, GrblHAL, etc.), but in most hobby CNC/laser stacks the meaning is:

- `M3` – Laser on, **constant power mode** (spindle-mode behavior)  
- `M4` – Laser on, **dynamic power mode** (laser-mode behavior; power scales with speed/direction)  
- `M5` – Laser off  

Below is how that plays out in practice for your setup.

---

### 1. What `M3` does (constant power)

With most Redline/J-Tech + Grbl(-based) controllers:

- `M3` turns the laser on at a fixed power based on `S`:
  - e.g. `S1000` with `$30=1000` ⇒ 100% power
  - e.g. `S500` ⇒ ~50% power
- Once enabled, **laser power does not change when the machine slows down or speeds up** (except when you explicitly send a new `S` value).
- If your controller is in *spindle mode* (not laser mode), this is literally “run spindle clockwise at this speed,” just mapped to laser PWM.

**Implications:**

- Fine for:
  - Simple tests (e.g. “does it fire?”)
  - Manual dwell burns (`G4 P0.5` to burn a dot)
  - Cutting at a steady feed when motion never slows on corners
- Risky for:
  - Raster engraving
  - Small details and corners  
  Because if the machine slows for tight corners but power stays the same, you get **over-burn**.

**Typical G-code pattern with `M3`:**

```gcode
M3 S800        ; laser on at ~80% (assuming $30=1000)
G1 X100 F2000  ; move while burning at constant power
M5             ; laser off
```

---

### 2. What `M4` does (dynamic / “laser mode” behavior)

In laser-oriented Grbl/Redline firmware, `M4` is *adaptive*. The firmware treats it as:

> “Laser on, but automatically scale power based on actual motion so energy per unit distance stays more constant.”

Key points:

- Power still comes from the `S` value, but:
  - If the head slows down in a corner, firmware reduces PWM so you don’t burn too deep/dark.
  - If the head accelerates back to full speed, PWM rises back toward the requested value.
- Some firmware also reduces or cuts power when the axis reverses direction (to prevent double-burn at direction changes).

**Implications with a 64W diode:**

- Much better for:
  - Photo/raster engraving
  - Fine line art
  - Vector engravings with lots of sharp corners
- Usually the mode you want if your CAM/post-processor supports `M4` and your controller is truly in *laser mode* (`$32=1` on classic Grbl or equivalent on Redline).

**Typical G-code pattern with `M4`:**

```gcode
M4 S800        ; dynamic laser on, 80% requested power
G1 X100 F2000  ; firmware scales power as speed changes
M5             ; laser off
```

---

### 3. How this specifically relates to J-Tech 64W + Redline

The J-Tech 64W itself doesn’t “know” about `M3` vs `M4`. It just sees a PWM input. The **controller + firmware** interpret `M3`/`M4` and generate the PWM signal.

Typical stack:

1. **Redline controller** runs Grbl/GrblHAL/variant.
2. G-code from your CAM (LightBurn, LaserGRBL, VCarve, etc.) uses:
   - `M4` for engraving (recommended)
   - `M3` sometimes for cutting.
3. Redline directs a PWM signal to the J-Tech module:
   - `S` value ⇢ PWM duty cycle.
   - `M3` = fixed duty.
   - `M4` = duty scaled with motion.

As long as:

- Your **max spindle speed** (or laser max) is set correctly (e.g. `$30=1000` or `$30=255` etc.), and  
- Your CAM’s device profile is set up correctly (e.g. LightBurn “GRBL-M3” vs “GRBL” vs “GRBL-LPC” / “GRBL HAL”),

then:

- `M3` will run J-Tech at **constant** power
- `M4` will run J-Tech at **motion-aware** power.

---

### 4. Which should you use?

**Engraving (especially photos, grayscale, or detailed logos):**

- Use `M4` *if* your controller supports dynamic laser mode.
- Make sure controller is in laser mode (for classic Grbl: `$$` should show `$32=1`).
- In LightBurn, choose a GRBL device type that supports `M4` (not strictly “GRBL-M3 only”).

**Simple vector cutting:**

- Either can work.
- Many people still prefer `M4` because it handles corner slowdowns better.
- Some CAM posts for CNC routers only emit `M3`; in that case, keep speeds and accelerations high and consistent to minimize overburn.

---

### 5. How to verify behavior on your machine

If you want to be certain how *your* Redline setup behaves:

1. **Run a constant-speed line with `M3`:**

   ```gcode
   M3 S600
   G1 X0 Y0 F3000
   G1 X100 Y0 F3000
   M5
   ```

   Expect: uniform burn along the line.

2. **Run a square with sharp corners with `M3`:**

   ```gcode
   M3 S600
   G1 X0 Y0 F3000
   G1 X50 Y0
   G1 X50 Y50
   G1 X0 Y50
   G1 X0 Y0
   M5
   ```

   If firmware slows at corners, you’ll often see darker corners (overburn).

3. **Repeat the square with `M4`:**

   ```gcode
   M4 S600
   G1 X0 Y0 F3000
   G1 X50 Y0
   G1 X50 Y50
   G1 X0 Y50
   G1 X0 Y0
   M5
   ```

   If `M4` is working as “laser mode,” those corner burns should be noticeably reduced.

---

### 6. If you tell me your exact stack, I can be more specific

If you can share:

- The exact firmware/controller name/version (e.g. “Redline running GrblHAL X.Y” or “Grbl 1.1h”), and
- The software you use to generate G-code (LightBurn / LaserGRBL / something else),

I can:

- Confirm exactly how `M3` and `M4` are implemented on that firmware,
- Suggest ideal settings (max S value, recommended device profile, sample config),
- Provide ready-to-run test files tuned for your J-Tech 64W.
