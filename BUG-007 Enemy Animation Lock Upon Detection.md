# [Bug] Enemy Animation Lock Upon Detection

| Field | Value |
|---|---|
| Severity | Low-Medium |
| Game Version | Quasimorph 1.1 Beta |
| Platform | Steam, Windows |
| Reported | 7 Dec 2026 |
| Reproducibility | Intermittent |
| Status | Fixed (developer confirmed) |

## Summary
Enemy NPCs may become stuck in an animation upon detecting the player, potentially affecting their subsequent actions.

## Steps to Reproduce
1. Encounter a hostile NPC during a mission.
2. Enter the NPC's line of sight, triggering its alerted state.
3. Observe the NPC's animation and behavior over subsequent turns.

The exact triggering conditions could not be consistently reproduced.

## Expected Results
Enemy NPCs complete their animations and continue performing actions according to their AI behavior.

## Actual Result
The affected NPC becomes stuck in an animation and remains stationary. In the observed instance, the NPC remained on the same tile until the player broke line of sight for two turns.

## Evidence
![NPC stuck in moving animation](QA%20Evidence/Animation%20lock.gif)

## Impact
The animation lock may interfere with enemy behavior, potentially leaving affected NPCs vulnerable during combat. However, it could not be determined whether the NPC's inactivity was caused by the animation lock or its AI decision-making.

## Notes
It was suspected that the issue occurred when an NPC attempted to reload or reposition immediately after detecting the player.

The developer acknowledged the report on the same day. The fix was documented in Beta Update 1.1.617s.b21e6a7, released on 11 Dec 2026.
