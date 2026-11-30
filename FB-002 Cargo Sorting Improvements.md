# [FEEDBACK] Cargo Sorting Takes Too Many Clicks: Category Tabs and a Smarter "Unload All"

| Field | Value |
|---|---|
| Type | UX / quality of life |
| Game Version | Quasimorph 0.7.1 |
| Reported | 13 Jul 2024 |
| Community response | 5 positive reactions; other players added their own ideas in the same thread |
| Status | Implemented in a later version (no credit given to individual posts) |

## Observation
Sorting items into the numbered cargo tabs requires clicking through too many items.

## Problem
The repeated clicking makes inventory management slow.

![Cargo screen before the update (screenshot from another player's post; I don't have my own)](QA%20Evidence/oldcargo.png)

## Suggestion
**Option 1: replace the numbered tabs with category tabs** (weapons, armor, medicine). This makes sorting easier but may not be welcome to players used to the current layout.

**Option 2: keep the numbered tabs and add:**
- a keybind to send an item to a chosen tab (for example Shift + tab number + click or hover);
- an "Unload All" that sends each item to the tab already holding that category, even if the tab isn't open;
- a way to assign a category to each tab.

## Rationale
Option 2 keeps the familiar layout and carries less risk. Option 1 is a bigger change but fixes the cause.

## Outcome
On 17 Sep 2025, the developers announced "Cargo Tab renaming and acceptance filters" as the most requested feature for the next major update. It first appeared in beta 0.9.6.419s.1f9b61a two days later, and I took part in that beta.

In the current version, a gear button on the cargo screen lets the player edit a cargo tab, including which items it holds. The sort button, which already existed, now works as a smarter sort: if a tab is set to hold junk, pressing sort in any open cargo moves all junk to that tab. Items in other tabs stay put until each tab is opened and sorted.

This matches the last part of my Option 2 (assignable categories per tab) and is close to my "smarter Unload All" idea, though it works through the sort button. The developers call it the most requested feature and other players suggested similar ideas, so I can't say my post led to it.

![Cargo screen in the current version [version]: the gear button edits the tab, and the header shows its category name](QA%20Evidence/newcargo.png)
