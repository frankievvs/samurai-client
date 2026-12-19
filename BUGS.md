# Bugs

Bug reports for Samurai Client, added by abcfrosty.

**For agents:** newest entries go at the bottom. Work on entries with `Status: open`.
When one is fixed, change its status to `fixed` (or tell abcfrosty) so it isn't picked up again.

**Before fixing a bug, check whether it still happens:**
- **Already fixed:** set the status to `fixed` and add a note naming the version or change that fixed it.
- **Duplicate of another entry or a known issue:** fix it once and mention both IDs in the notes.
- **Can't reproduce:** set the status to `needs info` and write what you tried, so abcfrosty can add details.
- **Not actually a bug (works as intended):** set the status to `not a bug` and explain briefly. If it's really a feature request, add it to SUGGESTIONS.md.

Always add a short `- Notes:` line explaining what you did, so abcfrosty can see what happened.

## Format

```
### B-001: Short title
- Status: open | in progress | fixed | needs info | not a bug
- Version: 1.7.10 | 1.8.9 | both | not specified
- Steps: how to make it happen
- Expected: what should happen
- Actual: what happens instead
- Notes: anything else (optional)
```

## Entries

### B-001: Waypoints module preview does not work
- Status: in progress
- Version: both
- Steps: Open the Waypoints module settings and use the preview.
- Expected: The preview shows how the waypoint will look.
- Actual: The preview doesn't work.
- Notes: Same as a report from Frankie. A waypoints audit is adding a preview with sample waypoints, plus transparency and style for the top bar, and fixing beams. Ships in the next update.

### B-002: Arrow color customization in the Team Color mod is wrong
- Status: in progress
- Version: both
- Steps: In the Team Color mod, change the arrow color.
- Expected: The arrow shows the color you picked.
- Actual: The arrow color comes out wrong.
- Notes: The arrow itself also needs a redesign, see S-007. Handled in the same waypoints work as B-001. The arrow will be checked pixel for pixel against the picked color. The redesign in S-007 is waiting on Frankie.

### B-003: Custom skies from texture packs don't show
- Status: fixed
- Version: both
- Steps: Load a resource pack that includes a custom sky.
- Expected: The pack's sky shows in-game.
- Actual: The default sky shows instead.
- Notes: Possibly a missing setting (or missing custom-sky support) that keeps pack skies from applying. If it's a setting, it should be on by default or easy to find.
- Notes: Not a setting. Samurai had no custom sky support. Adding native support for OptiFine and MCPatcher sky folders (sky properties, fades, blends, rotation, sun and moon), on by default as a Custom skies module. Fixed in 0.5.6 on 1.8.9 and 1.7.10. A new Custom skies module, on by default, draws OptiFine and MCPatcher sky folders (fades, blends, rotation, sun and moon), and the pack mixer's sky pick works too. 26.4.1 does not support pack skies yet.

### B-004: Team View arrow jitters while moving
- Status: in progress
- Version: both
- Steps: Turn on Team View with a teammate nearby, then walk, sprint or move the camera.
- Expected: The arrow above the teammate's head moves smoothly with them.
- Actual: The arrow jitters a lot while you or they are moving.
- Notes: Fix this as part of the arrow redesign already in progress (S-007 and B-002). It's likely the arrow position isn't interpolated with partial ticks, so it snaps between tick positions instead of following the smoothly rendered player.
- Notes: Sent to the waypoints and team arrow work (B-002, S-007). The arrow will follow the smoothly drawn player position each frame instead of snapping between ticks.

### B-005: FPS module – can't change the color of the "FPS" label, only the number
- Status: open
- Version: both
- Steps: Open the FPS module's settings and change the text color.
- Expected: You can color both the number and the "FPS" label, either together or separately.
- Actual: Only the number changes color. The word "FPS" keeps its default color.
- Notes: Probably an oversight. Check the other HUD modules that show a label plus a value (CPS, ping, coordinates, etc.) for the same problem, and give them all a label color and a value color.

### B-006: Waypoint beams still don't show (after the 0.5.8 fix)
- Status: open
- Version: 1.8.9 (probably both, likely not version-specific)
- Steps: On 0.5.8 or later, on ViperMC HCF, use `/f rally` or `/f home` so the server sets a waypoint, with beams turned on in the Waypoints module.
- Expected: Each waypoint shows a beam from its spot into the sky, as in the 0.5.8 notes and the Waypoints preview.
- Actual: No beam shows on the rally or f home waypoints. Labels and the rest seem to work. It probably affects all server waypoints, not just these two.
- Notes: 0.5.8 fixed beams for servers on Apollo older than 1.2.7, so this may be a different case: a newer Apollo, the older Lunar API (non-Apollo), a waypoint the server marks with no beam, or a render setting hiding it. If the cause isn't clear, set this to `needs info` and say what abcfrosty should check (server, version, settings), and he'll add it.

### B-007: Waypoint label text sticks out below its background at small sizes
- Status: open
- Version: 1.8.9 (probably both)
- Steps: In the Waypoints module, set the label scale low (for example 50%) and look at a waypoint label in the world.
- Expected: The text sits fully inside its background box at every scale.
- Actual: The bottom of the text goes slightly past the bottom edge of the background.
- Notes: Probably rounding when the label is scaled (the box height or text position isn't scaled the same way as the text, or the padding rounds to 0). Check it at every scale, including below 50% once S-023 lowers the minimum.

### B-008: Auto text – 1 second delay applies across different keys
- Status: open
- Version: both
- Steps: In Auto text (0.5.10), bind two lines to two different keys. Press one key, then the other key right after.
- Expected: Different keys send right away. Only pressing the same key again should wait, and only briefly.
- Actual: There's about a 1 second delay even when pressing a different key, so the cooldown seems to be shared by all keys instead of per key.
- Notes: Requested change: **no cooldown between different keys**, and lower the cooldown for pressing the **same key** again from 1 second to **0.3 seconds**. Still never repeat while a key is held down, so it can't spam. Related: S-012.

