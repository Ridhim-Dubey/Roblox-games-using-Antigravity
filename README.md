🎮 Roblox Game Development Skills for Antigravity
A comprehensive collection of specialized AI Agent Skills designed to transform Google Antigravity into a professional Roblox game development environment.

This ecosystem equips AI agents with specialized knowledge across the entire Roblox production pipeline, from initial game concepts and gameplay mechanics to advanced Luau programming, immersive environments, cinematic lighting, visual effects, multiplayer systems, and monetization.

## ✨ What This Project Offers

- **Game Design:** Engaging gameplay loops, progression systems, level design, and player retention.
- **Luau Engineering:** Clean, modular, scalable, and maintainable Roblox code.
- **3D Environments:** Detailed worlds, terrain, props, materials, and environmental storytelling.
- **Visual Excellence:** Advanced lighting, atmosphere, particles, VFX, and cinematic presentation.
- **UI/UX:** Professional interfaces, HUDs, inventories, shops, and responsive mobile layouts.
- **Gameplay Systems:** Combat, NPC AI, physics, quests, procedural generation, and multiplayer.
- **Monetization:** Gamepasses, Developer Products, virtual economies, and progression.
- **Optimization:** Performance profiling, memory management, networking, and mobile optimization.
- **Quality Assurance:** Testing, debugging, security, and release validation.

## 🎯 Vision

The goal is to create a reusable AI development ecosystem capable of supporting multiple Roblox game genres and production pipelines.

Rather than relying on one general-purpose AI agent, this project organizes development knowledge into specialized skills that collaborate like departments within a professional game studio.

**From the first prototype to a polished Roblox experience, the objective is to build games that look better, play better, and keep players coming back.**

## 🛠️ Built For

- Google Antigravity
- Roblox Studio
- Luau
- Roblox Creator Hub

## 📁 Structure

All specialized skills are organized into individual folders, each containing its own `SKILL.md`, workflows, technical guidelines, and quality-control requirements.

## 🚀 Philosophy

**Don't just generate games. Build experiences worth playing.**


# Roblox Game Development Skill Ecosystem

A complete, studio-grade collection of **Google Antigravity Agent Skills** designed to operate like a professional Roblox game development studio — from initial concept and creative direction through engineering, art, UI, monetization, optimization, QA, and LiveOps.

## Ecosystem Architecture

```text
.agents/skills/
├── README.md                              # Ecosystem overview & usage guide
├── roblox-studio-director/                # Central Technical Director & orchestrator
│   ├── SKILL.md
│   └── references/
│       ├── luau-coding-standards.md       # --!strict Luau, naming, task library, cleanup
│       ├── client-server-architecture.md  # Service boundaries, remotes, replication
│       ├── deprecated-apis-avoid-list.md  # Deprecated APIs & modern replacements
│       ├── game-development-checklist.md  # Concept -> Vertical Slice -> Alpha -> Beta -> Release
│       ├── qa-verification-checklist.md   # Multi-client, exploit, data, UI, monetization QA gate
│       └── project-structure-template.md  # Rojo & Studio DataModel template
├── roblox-creative-direction/             # 1. Core loop, pillars, FTUE, GDD
├── roblox-luau-engineering/               # 2. --!strict Luau, typed modules, memory safety
├── roblox-architecture-networking/        # 3. Remotes, DataStore/MemoryStore, replication
├── roblox-environment-3d-art/             # 4. Modular kits, PBR SurfaceAppearance, Terrain
├── roblox-lighting-vfx/                   # 5. Lighting tech, Atmosphere, ParticleEmitter, Beam
├── roblox-ui-ux-design/                   # 6. Responsive Scale UI, mobile/gamepad, TweenService
├── roblox-animation-audio/                # 7. Animator, marker events, SoundGroups, spatial audio
├── roblox-gameplay-ai/                    # 8. State machines, combat, PathfindingService AI
├── roblox-monetization-economy/           # 9. MarketplaceService, ProcessReceipt, PolicyService
├── roblox-performance-optimization/       # 10. MicroProfiler, StreamingEnabled, draw calls, memory
├── roblox-qa-security/                    # 11. Exploit audits, Local Server QA, TextService
└── roblox-liveops-analytics/              # 12. AnalyticsService, live tuning, seasonal events
```

## How It Works

1. **Progressive Disclosure**: Antigravity automatically discovers every skill in `.agents/skills/*/SKILL.md` and loads only the skill(s) relevant to the current task.
2. **Central Orchestration**: For full games or multi-system features, `roblox-studio-director` acts as the Technical Director, sequencing work across the 12 departments and enforcing studio gates.
3. **Shared Engineering Truth**: All engineering skills reference the central standards in `roblox-studio-director/references/` so code style, client-server security, and modern Creator Hub APIs stay consistent across every department.

## Core Studio Principles

- **Official Roblox Creator Hub APIs Only**: No invented APIs and no deprecated APIs (`wait`, `spawn`, `delay`, `Region3`, `FindPartOnRay`, `BodyVelocity`, `Humanoid:LoadAnimation`).
- **Luau First**: All scripts use `--!strict` Luau, typed exports, and `task.*` concurrency.
- **Server-Authoritative Multiplayer**: Clients handle input, camera, UI, and local FX prediction; the server validates and owns all gameplay state, currency, inventory, and persistence.
- **Custom Visual Craft**: Custom palettes, PBR materials, atmospheric lighting, and responsive cross-platform UI (Desktop, Mobile, Console) — never raw unstyled templates.
- **Evidence-Based QA**: Features are verified against the QA checklist before being reported as complete.
