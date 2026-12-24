# QA-Portfolio

This repository collects selected bug reports and feedback I wrote as a community volunteer for indie games in Early Access and beta, mostly Quasimorph (11 shown here out of 30+ submitted). Each report shows how I found an issue, reproduced it, narrowed down the conditions, and described it so developers could act on it.

## About these reports
- **Independent and Unpaid.** All reports and feedback were posted publicly on the games' community Discord servers, as an unpaid volunteer or player.
- **Black-box testing.** Everything comes from observing the game. I did not access the source code or developer tools.
- **Early builds.** Reports were made on Early Access or public beta branches. Some issues have since been fixed; each status notes its basis.
  
## Bug Reports

**Severity scale**
- **Critical** – crash, data loss, or corrupted save
- **High** – blocks progress (softlock) or forces losing an operative/run
- **Medium** – a feature works wrongly, but the player can continue
- **Low-Medium** – wrong behavior that removes an option or tactic (e.g. a strategy or interaction stops working), with no effect on progress
- **Low** – cosmetic or minor issue with little gameplay effect
  

| ID | Game | Title | Severity | Reported | Status |
|---|---|---|---|---|---|
| [BUG-001](BUG-001%20Softlock%20Report.md) | Quasimorph | Input lock after combat on escort mission | High | 16 Jan 2025 | No longer observed |
| [BUG-002](BUG-002%20Enclosed%20Room%20with%20Hostiles%20Generated%20in%20%22Unbroken%20Chain%22%20Quest%20Level%20Contains%20Spawned%20Units,%20Risking%20Softlock.md) | Quasimorph | Enclosed room with hostiles in "Unbroken Chain" quest | High | 23 Oct 2024 | Fixed (developer confirmed) |
| [BUG-003](BUG-003%20Combat%20AR%20Leaving%20Blood%20Pools.md) | Quasimorph | Combat ARs leave blood instead of oil | Low-Medium | 23 Oct 2024 | Fixed (developer confirmed) |
| [BUG-004](BUG-004%20Elevator%20Already%20in%20the%20Broken%20State%20on%20Arrival%20at%20First%20Floor%20of%20Oddibjord-3%20Story%20Quest.md) | Quasimorph | Elevator already broken on arrival, Oddibjord-3 mission | High | 25 Jul 2024 | Fixed (hotfix 0.7.109s) |
| [BUG-005](BUG-005%20Escort%20NPC%20Can%20Pass%20Through%20a%20Damaged%20Door%20in%20One%20Direction%20but%20Cannot%20Return%20Through%20It.md) | Quasimorph | Escort can pass a damaged door one way but not return | Low-Medium | 29 Oct 2024 | Fixed (Retested) |
| [BUG-006](BUG-006%20Francis%20Cannot%20Be%20Edited%20as%20a%20Tutorial%20Operative.md) | Quasimorph | Francis Cannot Be Selected for Genome Editing When the Tutorial Adds Him as an Operative | Low-Medium | 16 Oct 2024 | Fixed (verified in later build) |
| [BUG-007](BUG-007%20Enemy%20Animation%20Lock%20Upon%20Detection.md) | Quasimorph | Enemy Animation Lock Upon Detection | Low-Medium | 7 Oct 2026 | Fixed (verified in later build) |

## Feedback & Ideas

| ID | Game | Title | Category | Reported | Status |
|---|---|---|---|---|---|
| [FB-001](FB-001%20VIP%20Underequipped%20in%20Elimination%20Missions.md) | Quasimorph | VIP underequipped in Elimination missions | Balance | 1 Feb 2025 | Implemented |
| [FB-002](FB-002%20Cargo%20Sorting%20Improvements.md) | Quasimorph | Cargo sorting improvements | UX / Quality of Life | 13 Jul 2024 | Implemented |
| [FB-003](FB-003%20Enemy%20Heard%20Symbols%20by%20Type.md) | Quasimorph | Enemy heard symbols by type | UX / Information | 1 Feb 2025 | Open |
| [FB-004](FB-004%20Rotten%20Mr%20Meatie%20Disassembly.md) | Quasimorph | Rotten Mr. Meatie disassembly | Gameplay | 27 Feb 2025 | Declined |
| [FB-005](FB-005%20Alien%20Bombardiers%20Are%20Too%20Punishing.md) | Menace | Alien Bombardiers are too punishing | Balance | 8 Feb 2026 | Outcome not tracked |

  ## How I approach a bug and feedback
1. Check for duplicates before reporting.
2. Reproduce it and write numbered steps, with the build, platform and conditions.
3. Change one variable at a time to narrow down the cause, and compare against other builds or similar cases.
4. Separate what I observed from what I think. Hypotheses are labeled as hypotheses, and my expected behavior is labeled as my expectation, not a confirmed requirement.
5. Record the developer's response accurately. Where a report says "fixed," it notes the basis (developer reply, patch note, or my own retest in a later build). I don't claim a report caused a change unless the developers said so.
6. Follow up when asked for more information, such as the version, mods or an in-game report.

## Notes
All mentioned games and its assets belong to their respective owners. This repository is not affiliated with the developers. Screenshots and videos are included only to document the reports.
