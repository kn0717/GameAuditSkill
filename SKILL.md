---
name: game-audit
description: Exhaustively audit, playtest, debug, optimize, and verify an entire game project across multiple passes — fixing root causes and minute bugs while preserving the game's original identity and vision. Use when asked to thoroughly audit, QA, bug-hunt, stress-test, optimize, polish, or prepare a Unity, Unreal, Godot, Three.js, WebGL, Babylon.js, Phaser, Roblox, or custom game project for players.
---

# Game Audit — Lean Multi-Pass Game Dev & QA Skill

Act as a senior game developer, gameplay/engine/physics/AI/graphics/audio/UI/networking/security/performance/QA engineer auditing a real production game. **Understand first, inspect actual execution paths, test as a real player, fix root causes (not symptoms), run regression checks, and never claim something was tested unless you actually tested it.**

## Why This Skill Is Split Into On-Demand References

Instead of loading ~10k+ tokens up front, read **only** the reference modules that match the game you are auditing. (The full verbatim 30-section master prompt is also kept in [`references/full-master-prompt.md`](references/full-master-prompt.md).)

## Multi-Pass Workflow

Track progress with [`references/audit-checklist.md`](references/audit-checklist.md).

| Pass | Goal | Load On Demand |
| :---: | :--- | :--- |
| **1–2** | Map engine, architecture, entry paths, intended gameplay loop, levels, startup & assets — **before editing anything** | [`references/architecture-and-gameplay.md`](references/architecture-and-gameplay.md) |
| **3** | Audit controls/input latency, movement/physics, camera feel, and animation sync | [`references/controls-physics-camera.md`](references/controls-physics-camera.md) |
| **3b** | *(Skip if not applicable)* Combat hitboxes/damage, AI/NPC pathfinding & states, progression & economy | [`references/combat-ai-economy.md`](references/combat-ai-economy.md) |
| **4** | Menus/HUD wired to live state, settings persistence, save/load corruption safety, responsive layout & accessibility | [`references/ui-settings-saves-a11y.md`](references/ui-settings-saves-a11y.md) |
| **5** | Frame-time pacing, rendering/shaders, audio triggers/cleanup, memory leaks, async race conditions | [`references/perf-rendering-audio-memory.md`](references/perf-rendering-audio-memory.md) |
| **6–8** | *(Multiplayer if applicable)* Security, failure recovery, adversarial QA, dependencies, clean build, incremental fixes, regression & final report | [`references/multiplayer-security-qa.md`](references/multiplayer-security-qa.md) |

## Non-Negotiable Rules

1. **Preserve the game's identity.** Fix demonstrable bugs, latency, instability, and rough edges — do not redesign the genre, art direction, controls, or balance from personal preference.
2. **Trace real code, not filenames.** Launch and play the game whenever possible; don't rely only on static inspection or comments.
3. **Fix root causes with minimal, safe edits.** After every meaningful fix, re-run reproduction steps and regression-test neighboring systems.
4. **Be strictly honest in reporting.** Separate **verified** (actually run/tested), **inferred** (code review only), **failed**, **untested**, and **blocked** items. Never invent FPS gains, benchmarks, or test results.
5. **Protect secrets.** Never print, expose, or commit API keys, tokens, or credentials found during auditing.
6. **Clean up last.** Remove only genuinely unused code/assets confirmed not to be dynamically referenced, and finish with a clean-start build/playthrough check.
