# STATIC POINT — Studio 01 Plan

**Game:** Operation: Haunted Recovery  
**Slogan:** Silence is never safe.  
**Tagline:** Explore. Survive. Extract.

## Identity
- Studio: STATIC POINT
- Game: Operation: Haunted Recovery
- Genre: tactical co-op supernatural horror
- Perspective: first-person
- Players: 1–4 (initial target)
- Platform: PC
- Visual style: realistic low-poly
- Core inspirations: tactical team coordination and gadget roles, paranormal investigation, survival horror atmosphere

## Game pitch
A recovery team enters an abandoned warehouse to investigate a failed operation and retrieve missing records. A hostile paranormal presence manipulates the environment and creates escalating disturbances. Players coordinate, investigate, complete a recovery objective, and extract—or lose the mission.


## Core loop
1. Brief and choose a role/tool.
2. Enter and investigate the warehouse.
3. Gather evidence and complete the recovery objective.
4. React to supernatural events and manage limited resources.
5. Decide whether to continue or retreat.
6. Extract and review mission results.

## Main audience / platform
PC players who enjoy tactical teamwork, co-op horror, exploration, and mystery. The concept targets an audience comfortable with suspense and team communication. PC is the initial platform; controller support is a later consideration.

## Example player profiles
- **Riley, Tactical Player (example):** likes FPS and strategy, clear communication, teamwork, meaningful tools. Needs readable callouts and useful team roles.
- **Morgan, Horror Explorer (example):** likes mystery, exploration, suspense, and playing with friends. Needs immersive environments, clues, and surprises.

These are fictional profiles used to design for different player needs.


## Comparisons
- **Rainbow Six Siege:** tactical teamwork, planning, gadget-based roles. Difference: PvE paranormal investigation and survival, not PvP combat.
- **Phasmophobia:** ghost investigation, uncertainty, communication. Difference: structured recovery objectives and tactical exploration are central.
- **GTFO:** co-op tension and careful exploration. Difference: supernatural warehouse setting, investigation, and an adaptive haunting.

## Five must-have features
1. Co-op exploration (solo option; up to four players as target).
2. Paranormal entity behavior that reacts to team activity.
3. Search/recovery objective and extraction loop.
4. Distinct team roles and fictional utility tools.
5. Low-poly warehouse, lighting, ambience, and sound-driven tension.

## Three later features
- Additional maps.
- More entity types and behaviors.
- Advanced tool/gear customization.

## Two cuts
- PvP mode.
- Open-world map.

## Three-moment storyboard
1. **Opening — Arrival:** Action: arrive and enter the warehouse. Choice: check surroundings or move in. Result: begin investigation.
2. **Normal play — Search:** Action: search rooms and records. Choice: split up or stay together. Result: discover evidence; the haunting reacts.
3. **Tense moment — Disturbance:** Action: lights/sound/environment become unreliable and the entity appears. Choice: continue or retreat. Result: escape with evidence or fail the mission.

## Studio roles
| Job | Responsibility | Owner (proposed) |
|---|---|---|
| Design | Core loop, mission, rules | Studio Lead (me) |
| Code | Gameplay, systems, AI | Developer |
| Art | Characters, maps, props, UI | Artist |
| Sound | Ambience, cues, effects | Sound Designer |
| Testing | Bugs, playtests, usability | QA Tester |
| Ads | Trailer, screenshots, promotion | Marketing Lead |
| Player Support | Feedback, community, support | Community Manager |
| Project Management | Schedule, scope, coordination | Studio Lead (me) |


## 12-task board
| Stage | Task | Owner (proposed) |
|---|---|---|
| Try the idea | Research similar games | Design |
| Try the idea | Sketch warehouse layout and player loop | Design + Art |
| Try the idea | Define first objective and entity behavior | Design |
| Make it | Build a small warehouse graybox | Code + Art |
| Make it | Implement player movement and interaction | Code |
| Make it | Add mission objective, entity events, and audio | Code + Sound |
| Test it | Run internal playtests | QA + Team |
| Test it | Fix bugs and confusing interactions | Code + Design |
| Test it | Tune mission pacing and difficulty | Design + QA |
| Release it | Prepare store page and screenshots | Marketing + Art |
| Release it | Package build and release checklist | Code + Project Management |
| Release it | Launch, monitor feedback, and triage issues | Support + Team |

## Challenge: three weak spots
1. **Scope:** co-op, adaptive AI, traps, objectives, and multiple maps could be too large for a small project.
2. **Similarity:** tactical co-op plus ghosts may resemble existing games without a clear signature mechanic.
3. **Clarity:** players may not understand what the entity can do or how to make informed choices.

### Selected fix: scope control
Start with **one warehouse, one entity, one recovery objective, and a short playable mission**. Keep four-player co-op as the target design, but prototype the core loop in a small slice first. Add maps and enemy variety only after the loop works and is fun. This makes the plan more realistic and gives the game a clear first milestone.

## Folder contents
- `README.md` — full concept and decisions
- `feature-list.md` — feature scope and cut list
- `storyboard.md` — three gameplay moments
- `jobs-and-board.md` — studio roles and 12 tasks
- `weak-spots.md` — risks and chosen scope fix
- `assets/` — generated visual concept boards
