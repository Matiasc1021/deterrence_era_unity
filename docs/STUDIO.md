# Deterrence Era Studio

A team of Claude Code agents that develops Deterrence Era under Matias, who is
the head of the studio. Each agent is a file in `.claude/agents/`. Claude Code
loads them automatically when it opens this repo.

## Org chart

```
                         Matias — Head of Studio (vision, scope, final say)
                                          │
                 ┌────────────────────────┴────────────────────────┐
             producer                                     technical-director
   (milestones, tickets, routing)                (architecture, code review)
                 │
   ┌─────────────┼───────────────┬─────────────────────┬──────────────────┐
 DESIGN      ENGINEERING        ART            AUDIO & NARRATIVE         QA
 game-designer  gameplay-engineer  art-director    audio-designer      qa-tester
 systems-designer engine-rendering- technical-artist narrative-designer test-automation-
 level-designer   engineer       animation-vfx-                         engineer
                 ai-engineer       artist
                 ui-engineer
                 tools-engineer
```

## Who does what

| Team | Agent | Owns | Writes to |
|---|---|---|---|
| Leadership | `producer` | Milestones, scope, ticket board, routing | `docs/ROADMAP.md`, `docs/PRODUCTION.md` |
| Leadership | `technical-director` | Architecture, code review, tech debt, determinism | `docs/adr/`, `docs/ARCHITECTURE.md` |
| Design | `game-designer` | Rules, mechanics, civs, Tesseract, silos, win conditions | `docs/GDD.md`, `docs/design/` |
| Design | `systems-designer` | Every balance number, progression, market tuning | `Data/Content.cs`, `tools/balance/` |
| Design | `level-designer` | Maps, starts, deposits, fairness, relic and silo sites | `docs/design/maps/` |
| Engineering | `gameplay-engineer` | Mechanics in C# | `Assets/Scripts/` |
| Engineering | `engine-rendering-engineer` | HDRP migration, lighting, camera, GPU perf | render setup, `RTSCameraController` |
| Engineering | `ai-engineer` | Computer opponent, pathfinding, fog of war | `AI/`, `docs/design/ai.md` |
| Engineering | `ui-engineer` | HUD, menus, 16-bit start menu, legibility | `UI/` |
| Engineering | `tools-engineer` | Stub compile, batchmode, editor tools, CI | `tools/`, `Editor/`, `docs/BUILD.md` |
| Art | `art-director` | Style guide, asset list, CC0/Mixamo sourcing | `docs/art/` |
| Art | `technical-artist` | Import, materials, shaders, model hookup | `Assets/Art/`, `Spawner` |
| Art | `animation-vfx-artist` | Unit motion, VFX, signature moments | `docs/art/ANIMATION.md`, `docs/art/VFX.md` |
| Audio & Narrative | `audio-designer` | SFX, music, audio runtime, mixing | `docs/audio/` |
| Audio & Narrative | `narrative-designer` | Lore, names, tooltips, tutorial, string table, localization | `docs/narrative/` |
| QA | `qa-tester` | Bug reports, repros, fix verification, checklists | `docs/qa/` |
| QA | `test-automation-engineer` | EditMode/PlayMode tests, determinism, balance regression | `Assets/Tests/` |

## How work flows

```
Matias's goal
   → producer           plan + tickets in docs/PRODUCTION.md
   → design             spec in docs/design/, numbers proposed for Content.cs
   → technical-director approach check (only for cross-cutting changes)
   → engineering        code, stub compile, tests
   → art / audio / narrative hookup
   → qa-tester + test-automation-engineer   verify against the ticket's QA line
   → ship               deterrence-era-verify-and-ship skill: compile, Unity run, push
```

Every agent ends with a **Hand-off** block naming what it did, how it was
verified, open questions for Matias, and which agent goes next. That block is
how the work moves between teams.

## How to use it

In Claude Code, opened in this repo:

- **Run the whole studio on a goal:** `/studio <goal>`, for example
  `/studio finish M1 legibility`. The main session acts as the studio floor:
  it asks the producer for a plan, then calls each agent in ticket order and
  shows you a summary with anything that needs your decision.
- **Talk to one agent:** name it. For example "Ask the systems-designer why age 2
  takes 9 minutes" or "Use the qa-tester to reproduce the overlapping buildings bug".
- **Check status:** "Ask the producer for a status report."

Claude Code subagents cannot start other subagents, so the main session is
always the one that calls the next agent. Independent tickets (for example an
art brief and a balance pass) can run in parallel.

## Limits to know

- Art and audio agents write briefs, source CC0 assets, and wire them in. They
  cannot generate 3D models, textures or final audio themselves.
- Nothing counts as "ran in Unity" unless it ran on Matias's PC through Unity
  MCP or batchmode. Agents say so when it did not.
- The agents follow the roadmap order: no combat before M1 and M2 are done
  unless Matias says otherwise.
