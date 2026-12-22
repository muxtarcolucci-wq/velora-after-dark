# VELORA 2.0 — Living World Architecture

## Product direction
A mobile-first 3D life simulation. The first milestone is a single-player, browser-delivered vertical slice with autonomous fictional adult NPCs. Realistic visual fidelity is staged: the current milestone uses procedural 3D humanoid prototypes; production-quality people require licensed rigged character assets, PBR textures, facial rigs and animation clips.

## Runtime
- **Client:** Three.js (WebGL), ES modules, responsive touch controls, iPhone Safari/PWA.
- **World simulation:** deterministic entity state plus lightweight behavior state machines (wander, idle, socialize, work, rest).
- **NPC profile:** name, personality traits, mood, needs, relationship score, memory events, current goal and daily schedule.
- **Persistence:** local save in browser storage for prototype. Later: authenticated backend and cloud save.
- **Content:** original fictional characters only. No real-person likenesses without consent.

## NPC architecture
Each NPC owns:
1. Identity/profile and personality parameters.
2. Needs (energy, social, fun, comfort).
3. Schedule planner (time-of-day activity and destination).
4. Behavior state machine and navigation target.
5. Short event memory and relationship values.
6. Dialogue policy selected from context, mood and relationship.

The current vertical slice implements wandering/idle states, proximity-based interaction, per-character dialogue, friendship and player stats. It is local simulation, not a remote generative-AI model. This keeps it fast, private and usable offline.

## Planned milestones
- **M0 — Playable 3D slice:** street environment, touch movement/look, procedural humanoids, autonomous wandering, dialogue, local save.
- **M1 — Character realism:** licensed rigged humanoid models, skin/hair/clothing PBR materials, idle/walk/talk animations, facial expressions and lip-sync.
- **M2 — Life simulation:** day/night schedules, work, home, needs, economy, shops and relationship progression.
- **M3 — AI dialogue:** server-side LLM gateway, structured NPC context, safety filters, memory summaries, rate limits and consent/privacy controls. API keys must never ship in the browser.
- **M4 — World expansion:** interiors, vehicles, navigation mesh, quests and ambient crowd simulation.
- **M5 — Optional multiplayer:** separate authoritative server, identity, moderation and synchronized world state.

## Performance and safety
- Mobile device pixel ratio capped; avoid expensive real-time shadows on low-end devices.
- Pool crowd entities and use LOD/instancing as population grows.
- AI inhabitants are fictional adults. Do not generate or imply real people's identities.
- Keep user data local in prototype; disclose any future cloud storage and provide deletion controls.
- No production claim until asset licensing, accessibility, device QA, security and performance tests are complete.
