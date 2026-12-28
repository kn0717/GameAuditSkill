<div align="center">

<img src="assets/demo.svg" width="840" alt="GameAuditSkill terminal workflow demo" />

# GameAuditSkill

**Give any coding agent a lean, multi-pass game QA skill that checks your whole game like a real player and a senior game dev — not just "does it launch?"**

[![License: MIT](https://img.shields.io/badge/License-MIT-3fb950?style=flat-square)](LICENSE)
[![Format: SKILL.md](https://img.shields.io/badge/Format-SKILL.md-58a6ff?style=flat-square)](SKILL.md)
[![Entry Load](https://img.shields.io/badge/Entry_Load-~3.5_KB-bc8cff?style=flat-square)](SKILL.md)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-d29922?style=flat-square)](#how-to-use-it)

</div>

A game that opens without crashing can still hide sluggish controls, frame-rate-dependent physics, stacked audio on retry, broken save recovery, stuck AI, memory leaks, or dead UI buttons.

**`GameAuditSkill`** works with any coding agent (**Claude Code**, **Codex**, **Gemini**, **Antigravity**, **Cursor**, **Windsurf**) and isn't tied to an engine — **Unity**, **Unreal**, **Godot**, **Roblox**, **Three.js / WebGL**, **Babylon.js**, **Phaser**, vanilla **HTML5/CSS/JS**, or custom.

---

## How to Use It

### 1. Install as a Skill *(Claude Code / Antigravity — use in any project)*

**macOS / Linux:**
```bash
# Claude Code
git clone https://github.com/kn0717/GameAuditSkill.git ~/.claude/skills/game-audit

# Antigravity
git clone https://github.com/kn0717/GameAuditSkill.git ~/.gemini/antigravity/skills/game-audit
```

**Windows (PowerShell):**
```powershell
# Claude Code
git clone https://github.com/kn0717/GameAuditSkill.git "$env:USERPROFILE\.claude\skills\game-audit"

# Antigravity
git clone https://github.com/kn0717/GameAuditSkill.git "$env:USERPROFILE\.gemini\antigravity\skills\game-audit"
```

Then open **any** game folder and paste:
> Run a full multi-pass game-audit on this project. Fix root causes, run regression checks, and report strictly what you verified.

*(The agent reads `SKILL.md` automatically and loads only the `references/` files your game needs.)*

### 2. Use Without Installing *(Cursor / Codex / Windsurf / Any Agent)*

Copy `SKILL.md` and the `references/` folder into your game's folder (or your tool's rules/skills directory), then paste:
> Read `SKILL.md` and follow it to audit this entire game across multiple passes. Load only the relevant files from `references/`, fix root causes, run regression checks, and end with an honest report separating what you actually verified from what you couldn't run.

### 3. Plain Web Chat *(ChatGPT / Claude.ai / Gemini)*

Open **[`references/full-master-prompt.md`](references/full-master-prompt.md)**, click **Raw**, copy it, and paste it at the start of your chat along with your game files or zip.

---

## The Files

Most mega-prompts dump 10,000+ tokens into every chat — even when your game has no multiplayer, combat, or save system. This skill uses **progressive disclosure** so agents stay sharp and fast:

| File | What it does |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | The lean entry point (~3.5 KB). Sets the multi-pass loop, honesty rules, and routing table |
| [`references/audit-checklist.md`](references/audit-checklist.md) | Pass 1–8 checkbox tracker for keeping multi-pass runs organized |
| [`references/architecture-and-gameplay.md`](references/architecture-and-gameplay.md) | Project discovery, vision, player journey, levels, startup & assets |
| [`references/controls-physics-camera.md`](references/controls-physics-camera.md) | Input latency, movement/physics, camera feel & animation sync |
| [`references/combat-ai-economy.md`](references/combat-ai-economy.md) | *(Optional)* Combat hitboxes/damage, AI/NPC pathfinding, progression & economy |
| [`references/ui-settings-saves-a11y.md`](references/ui-settings-saves-a11y.md) | Menus/HUD, settings persistence, save/load safety, layouts & accessibility |
| [`references/perf-rendering-audio-memory.md`](references/perf-rendering-audio-memory.md) | Frame pacing, rendering/shaders, audio cleanup, memory leaks & async races |
| [`references/multiplayer-security-qa.md`](references/multiplayer-security-qa.md) | *(Multiplayer optional)* Security, failure recovery, adversarial QA, builds & reporting |
| [`references/full-master-prompt.md`](references/full-master-prompt.md) | Complete single-file verbatim 30-section prompt (5,905 words) if you prefer one paste |

### What it insists on

- **Understand before editing.** Map real execution paths and game intent before changing a single line.
- **Keep your game's soul.** Fixes bugs, latency, and instability without redesigning your art, controls, or balance.
- **Play, don't just read.** Launches and exercises the game whenever the environment supports it.
- **Root causes + regression checks.** Minimal, safe patches — then re-tests neighboring systems.
- **Reports are honest.** Never fakes FPS numbers, benchmarks, or test runs; anything skipped is clearly marked *untested* or *blocked*.

---

## Real Example — Auditing [`SlideIt`](https://github.com/kn0717/SlideIt)

Running the lean `SKILL.md` workflow on a real vanilla HTML/CSS/JS puzzle game (`SlideIt`) skipped `combat-ai-economy.md` and multiplayer checks, then caught these real issues:

| Severity | Finding (Verified) | How It Was Caught |
| :---: | :--- | :--- |
| **Bug** | `compileEquation("1,2")` silently evaluates as `f(x) = 2` via JS's comma operator instead of rejecting the input | Executed `compileEquation` in Node.js against 35 edge-case inputs |
| **Bug** | Game inputs behind `#startScreen` stay focusable/submittable on init before clicking **New game** | Static trace of `setupRound()` & `index.html` focus flow |
| **Bug** | Touch panning uses `{ passive: true }` with no `touch-action: none` on the canvas and no `e.touches.length` guard | Static check of `js/game.js` + `css/style.css` |
| **Bug** | Window resize/rotation updates canvas size without checking if the active cube/portal moved off-screen or behind `.panel` | Static trace of `resizeCanvas()` vs `level` |
| **Perf** | `panelEl.getBoundingClientRect()` and `canvas.getBoundingClientRect()` are called inside both `drawAxisLabels()` and `drawCurveLabel()` every frame | Static trace of `render()` loop |
| **Cleanup** | Unused constants `GRID_MIN` / `GRID_MAX` in `js/game.js`; closing `creditsSheet` / `quitSheet` doesn't restore focus to the opener button | Static audit of `js/game.js` |

*(Verified positives noted too: `style.css` already supports `prefers-reduced-motion` and `:focus-visible`, and `typesetHTML()` escapes `&` and `<`. Live browser rendering, physics feel, and Web Audio playback were marked **untested** because this pass ran via Node.js + static inspection — exactly following the skill's honesty rule.)*

---

## Follow-up Prompts

After a full run, you can re-check one weak spot at a time:

- **Controls feel laggy:** *"Re-run Pass 3 using `references/controls-physics-camera.md`. Focus strictly on input latency, frame-rate-dependent movement, and camera smoothing."*
- **Stutters or leaks:** *"Re-run Pass 5 using `references/perf-rendering-audio-memory.md`. Check retries and scene reloads for stacked audio, uncleaned listeners, or frame-time spikes."*
- **Menus / mobile / saves:** *"Re-run Pass 4 using `references/ui-settings-saves-a11y.md`. Test rapid menu toggles, corrupt/missing saves, and small/ultrawide screens."*
- **Final sign-off:** *"Run a clean-start Pass 8 check from `references/multiplayer-security-qa.md`. Report passed, failed, inferred, and untested items separately."*

---

## Why I Made It

While building small browser and 3D games with coding agents, I noticed agents kept stopping as soon as a build succeeded — missing subtle issues like stacked sound effects, frame-rate-dependent jumps, awkward input timing, and half-wired settings.

I put together this master prompt and split it into an on-demand `SKILL.md` so any coding agent can audit a game thoroughly across multiple passes without burning context on irrelevant systems.

## What It's For, and What It Isn't

- **What it's for:** Deep multi-pass technical/QA audits, catching subtle bugs after building a playable game, tightening feel, and keeping agents honest about what they actually tested.
- **What it isn't:** A substitute for real human playtesters telling you whether your game is *fun*, or a magic one-shot button for shipping a commercial studio game without iterating yourself.

## License

[MIT](LICENSE) — free to use, modify, share, and adopt in personal or commercial projects.
