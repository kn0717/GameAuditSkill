# Multi-Pass Game Audit Checklist

Quick companion checklist for tracking passes when running [`SKILL.md`](../SKILL.md).

## Pass 1 — Architecture & Intent
- [ ] Identify engine, framework, language, dependencies, and build pipeline
- [ ] Map startup sequence, entry scene, game loop, state ownership, and execution paths
- [ ] Document genre, primary gameplay loop, intended feel, and mechanics to preserve

## Pass 2 — Runtime & Player Journey
- [ ] Launch the game and play from clean state
- [ ] Test menus, HUD, tutorials, levels, checkpoints, death, respawn, win/end states
- [ ] Audit hidden / dynamically loaded / progression-gated features

## Pass 3 — Core Gameplay Systems
- [ ] Controls & input responsiveness (keyboard, mouse, controller, touch, simultaneous/rapid inputs)
- [ ] Movement, physics, frame-rate independence, collisions, tunneling, slopes
- [ ] Camera behavior, clipping, smoothing latency, transitions
- [ ] Combat hit detection, ranges, timing, cooldowns, ammo, damage registration
- [ ] AI / NPC pathfinding, states, line-of-sight, stuck states, scaling
- [ ] Levels, triggers, boundaries, softlocks, transitions
- [ ] Animation transitions, root motion, event sync

## Pass 4 — UI, Settings, Saves & Economy
- [ ] Every menu, button, overlay, slider, tooltip, and HUD counter wired to live state
- [ ] Settings persistence across restart and edge/invalid values
- [ ] Save/load integrity, corruption handling, versioning, interrupted writes
- [ ] Progression, unlocks, currency, rewards granted exactly once

## Pass 5 — Performance, Rendering, Audio & Memory
- [ ] Frame-time pacing, CPU/GPU bottlenecks, GC spikes, loading times
- [ ] Materials, shaders, lighting, shadows, overdraw, z-fighting
- [ ] Audio triggers, looping, mixing, cleanup across scene changes
- [ ] Memory leaks, event subscriptions, timers, async cancellations

## Pass 6 — Multiplayer, Security, Layout & Accessibility
- [ ] Server authority, replication, latency/disconnect recovery, cleanup
- [ ] Secrets/API keys, save tampering, input validation, untrusted content
- [ ] Resolutions, aspect ratios, ultrawide, mobile safe areas, resize behavior
- [ ] Contrast, readability, subtitles, colorblind cues, key rebinding, keyboard/ARIA nav

## Pass 7 — Failure Modes, Assets, Cleanup & Adversarial Testing
- [ ] Missing assets, corrupt saves, network failures, rapid menu/pause/scene spam, race conditions
- [ ] Unused/duplicate assets verified before removal
- [ ] Dead code, unused imports, stale debug logs cleaned

## Pass 8 — Incremental Fixes, Regression & Final Clean-Start Verification
- [ ] Root-cause fixes implemented with smallest safe scope
- [ ] Regression tests re-run after every meaningful change
- [ ] Clean-start build & end-to-end playthrough completed
- [ ] Final report strictly separates verified vs. inferred vs. untested/blocked items
