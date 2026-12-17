---
description: "Run the Deterrence Era studio on a goal: producer plans, each team's agent works its tickets in order, QA verifies."
argument-hint: "<goal, e.g. \"finish M1 legibility\">"
---

You are running the Deterrence Era studio floor for Matias, the head of studio.
Goal: $ARGUMENTS

Read `docs/STUDIO.md` first. Then:

1. Call the `producer` agent with the goal. It returns a ticket plan and writes it to `docs/PRODUCTION.md`.
2. If the plan has items under "needs Matias", stop and ask him those questions before building anything that depends on them. Work on tickets that do not depend on them.
3. Work through the tickets in dependency order. For each one, call the owner agent named on the ticket and pass it the ticket text plus the previous agent's Hand-off block. Run independent tickets in parallel.
4. For any change that touches more than one system, the HDRP migration, pathfinding or determinism, call `technical-director` to approve the approach before engineering starts and to review the diff after.
5. When a ticket's engineering is done, call `qa-tester` (and `test-automation-engineer` if a test should guard it) with the ticket's QA line.
6. When the goal's tickets pass QA, use the `deterrence-era-verify-and-ship` skill if installed: compile check, Unity tests and Play-mode smoke test, then commit and push.
7. Report to Matias: what shipped, what was verified and how (say plainly if it was not run in Unity), what is still open, and decisions he needs to make.
