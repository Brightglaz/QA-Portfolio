# [BUG] Francis Cannot Be Selected for Genome Editing When the Tutorial Adds Him as an Operative (Beta)

| Field | Value |
|---|---|
| Severity | Low-Medium |
| Game Version | Quasimorph 0.8.1 (Steam beta branch) |
| Platform | Steam, Windows |
| Reported | 16 Oct 2024 |
| Reproducibility | Always, when the training/tutorial is chosen with random operatives |
| Mods | None. All mods were disabled to rule out a conflict, with the same result. |
| Status | Fixed (verified in later build) |

## Summary
When a new game starts with random operatives and the training/tutorial is chosen, one of the operatives is guaranteed to be Francis. He replaces one of the random operatives, effectively removing one of the randomized operative. His genome cannot be edited: he does not appear in the "Select the operator to develop" list, even though he is in the roster and his clone can be replicated.

## Steps to Reproduce
1. Start a new game and choose random operatives (4 by default in my settings).
2. Choose the training/tutorial.
3. Check the roster. Francis is one of the operatives.
4. Open the screen for selecting which operative to develop.
5. Francis is not listed.

## Expected Result
Every operative in the roster, including Francis, can be selected for genome editing. Alternatively, he is not added in place of a random operative.

## Actual Result
Francis is in the roster but cannot be edited, and he uses up one of the random operatives slots (There should be 4 operatives on the left and 3 on the right; the left shows one extra because I gained another operative).

## Evidence
![Left: Francis is in the operative list. Right: Francis is missing from the "Select the operator to develop" list](QA%20Evidence/Random_Operative_setting_francis_missing.png)

## Impact
Players who choose the tutorial lose one random operative and get one with reduced functionality.

## Notes
- A developer replied that the player must find Francis' chip first, so at the time the limitation appeared to be intended.
- I argued that if his clone can be replicated, he should be editable, and that as a member of the roster he should be treated like the other operatives.
- I also suggested an alternative: four random operatives plus a one-life Francis, usable until he dies and not replicable until the player finds his chip.

## Outcome
Fixed in a later version (version not tracked). I observed that Francis is no longer added automatically: players only have him if he comes up among the randomized operatives. This resolves the slot problem in a different way from my suggestions. I know this from playing, not from patch notes.
