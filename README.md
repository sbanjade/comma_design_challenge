# openpilot · confidence UI

**comma.ai design challenge submission — Sachin Banjade**

🔗 **[Live Demo](https://github.com/sbanjade/comma_design_challenge)**

---

## The Problem

openpilot is a level 2 system — it doesn't handle all driving situations. It knows when it's likely to make a mistake, but currently that information isn't communicated to the driver until it's too late:

- **Confidence:** No indication of how reliable the system is at any given moment
- **Physical limits:** No warning when approaching steering torque, brake, or acceleration limits — only an audible alert *after* the limit is hit, which is frequently more annoying than useful

The driver is essentially flying blind until something goes wrong.

---

## The Solution

A minimal, always-visible heads-up display that communicates two things simultaneously:

### 1. Confidence Ring
A circular arc that reflects openpilot's confidence as a **continuous analog signal** — not three discrete states with hard cutoffs. The arc smoothly transitions:

```
GREEN  →  openpilot is reliable, disengage < once per 10 min
YELLOW →  uncertain, may need intervention every few minutes  
RED    →  expected to struggle, disengage likely within seconds
```

The analog approach matters. A binary "good/bad" indicator creates false precision. A smooth spectrum lets the driver build intuition over time — they learn what 60% feels like vs 40% without ever reading a label.

### 2. Limit Bars
Three slim bars at the bottom of the screen show how close the system is to its physical limits in real time:

```
STEERING TORQUE  ████░░░░░  45%
BRAKE PRESSURE   ██░░░░░░░  20%  
ACCELERATION     ███░░░░░░  30%
```

Color shifts from **green → amber → red** as each limit approaches. The driver gets a visual heads-up *before* the system runs out of authority — not an angry beep *after*.

### 3. TAKE CONTROL Alert
The alert only fires when **both** conditions are true:
- Confidence drops below 15%
- At least one physical limit exceeds 85%

This filters out the majority of false positives that make current alerts frustrating. A low-confidence moment during normal cruising doesn't need an alert. A low-confidence moment while simultaneously maxing out steering torque does.

---

## Design Principles

**Flat UI throughout.** Qt enforces flat design — no gradients, shadows, or depth effects. Color is the only signal carrier, which forces clarity and makes the UI readable in direct sunlight.

**Glanceable in under 1 second.** At highway speed, the driver can't read text. The confidence ring communicates state through color and arc length — both readable in peripheral vision without focus.

**Analog, not discrete.** The confidence spectrum is continuous. There's no cliff between "uncertain" and "critical" — the system knows that, and the UI should reflect it.

**Ambient glow.** A subtle glow behind the device matches the confidence color, providing a peripheral vision cue without requiring the driver to look directly at the screen.

**Reduce alert fatigue.** The current audible alert fires at the worst moment — when the system is already failing. The new limit bars give the driver a 10–15 second warning window to prepare for takeover. The hard alert is a last resort, not a first notification.

---

## Interaction

The demo lets you explore the full state space interactively:

| Control | What it does |
|---|---|
| **RELIABLE / UNCERTAIN / CRITICAL** buttons | Jump to representative preset states |
| **Confidence slider** | Drag the analog confidence value continuously |
| **Limit sliders** | Simulate approaching physical limits in real time |

Watch how the ring color, path line opacity, and limit bar colors all update simultaneously — the system communicates coherently, not in isolated pieces.

---

## Files

```
index.html   — standalone interactive demo, no dependencies, no build step
README.md    — this file
```

No framework, no build tooling. Pure HTML/CSS/JS — intentionally minimal to match the embedded Qt environment openpilot runs in.

---

## About

Built by **Sachin Banjade** as a submission for the comma.ai design challenge.

- GitHub: [github.com/sbanjade](https://github.com/sbanjade)
- Portfolio: [sachinbanjade.com](https://sachinbanjade.com)
- LinkedIn: [linkedin.com/in/sachin-banjade-345339248](https://linkedin.com/in/sachin-banjade-345339248)