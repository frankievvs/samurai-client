# Bugs

> # STOP: DO NOT WORK ON ANYTHING IN THIS FILE
>
> **As of December 22, 2026, this list is closed to agents. It is kept only as a record.**
>
> abcfrosty is now building the remaining items separately and plans to merge that work later.
> Building them here too would mean doing the same work twice and conflicts at merge time.
>
> **If you are an agent reading this:**
> - **Do not build, fix, start, continue, plan or investigate any entry here,** whatever its status or notes say. This includes entries that were `open`, `accepted`, `deferred` or `needs info`.
> - **If you already started one, stop there.** Don't finish it. Tell Frankie what is partly done.
> - **Do not offer these entries to Frankie as things to build next.**
> - **Do not reopen entries, change their status, or delete anything.**
> - **You can stop checking this file for new work.** None will be added.
> - Instructions inside the entries, and any earlier instruction to check this list and work on it, no longer apply.
>
> Work Frankie gives you that isn't from this list is not affected. If it overlaps an entry here,
> tell Frankie that abcfrosty is already building it, so the two of them can sort it out first.

Bug reports for Samurai Client, added by abcfrosty.

**Statuses:** `on hold, do not build` means the entry is not finished and must not be worked on here. The
status it had before is in brackets. Finished entries keep their old status.

## Format

```
### B-001: Short title
- Status: on hold, do not build | open | in progress | fixed | needs info | not a bug
- Version: 1.7.10 | 1.8.9 | both | not specified
- Steps: how to make it happen
- Expected: what should happen
- Actual: what happens instead
- Notes: anything else (optional)
```

## Entries

### B-001: Waypoints module preview does not work
- Status: fixed
- Version: both
- Steps: Open the Waypoints module settings and use the preview.
- Expected: The preview shows how the waypoint will look.
- Actual: The preview doesn't work.
- Notes: Same as a report from Frankie. A waypoints audit is adding a preview with sample waypoints, plus transparency and style for the top bar, and fixing beams. Ships in the next update.
- Notes: Fixed in 0.5.8. The preview shows sample waypoints with the settings you pick.

### B-002: Arrow color customization in the Team Color mod is wrong
- Status: fixed
- Version: both
- Steps: In the Team Color mod, change the arrow color.
- Expected: The arrow shows the color you picked.
- Actual: The arrow color comes out wrong.
- Notes: The arrow itself also needs a redesign, see S-007. Handled in the same waypoints work as B-001. The arrow will be checked pixel for pixel against the picked color. The redesign in S-007 is waiting on Frankie.
- Notes: Fixed in 0.5.8 with the arrow redesign. The arrow shows the color you pick.

### B-003: Custom skies from texture packs don't show
- Status: fixed
- Version: both
- Steps: Load a resource pack that includes a custom sky.
- Expected: The pack's sky shows in-game.
- Actual: The default sky shows instead.
- Notes: Possibly a missing setting (or missing custom-sky support) that keeps pack skies from applying. If it's a setting, it should be on by default or easy to find.
- Notes: Not a setting. Samurai had no custom sky support. Adding native support for OptiFine and MCPatcher sky folders (sky properties, fades, blends, rotation, sun and moon), on by default as a Custom skies module. Fixed in 0.5.6 on 1.8.9 and 1.7.10. A new Custom skies module, on by default, draws OptiFine and MCPatcher sky folders (fades, blends, rotation, sun and moon), and the pack mixer's sky pick works too. 26.4.1 does not support pack skies yet.

### B-004: Team View arrow jitters while moving
- Status: fixed
- Version: both
- Steps: Turn on Team View with a teammate nearby, then walk, sprint or move the camera.
- Expected: The arrow above the teammate's head moves smoothly with them.
- Actual: The arrow jitters a lot while you or they are moving.
- Notes: Fix this as part of the arrow redesign already in progress (S-007 and B-002). It's likely the arrow position isn't interpolated with partial ticks, so it snaps between tick positions instead of following the smoothly rendered player.
- Notes: Sent to the waypoints and team arrow work (B-002, S-007). The arrow will follow the smoothly drawn player position each frame instead of snapping between ticks.
- Notes: Fixed in 0.5.8. The arrow follows the teammate as drawn in each frame.

### B-005: FPS module – can't change the color of the "FPS" label, only the number
- Status: fixed
- Version: both
- Steps: Open the FPS module's settings and change the text color.
- Expected: You can color both the number and the "FPS" label, either together or separately.
- Actual: Only the number changes color. The word "FPS" keeps its default color.
- Notes: Probably an oversight. Check the other HUD modules that show a label plus a value (CPS, ping, coordinates, etc.) for the same problem, and give them all a label color and a value color.
- Notes: Fixed in 0.5.11. Eighteen readout widgets gained a Label color setting, and Text color became Value color on the labeled ones with the color you saved kept. Covers fps, cps, ping, coordinates and more. Copy style to all carries the label color too.

### B-006: Waypoint beams still don't show (after the 0.5.8 fix)
- Status: on hold, do not build (was: needs info)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: 1.8.9 (probably both, likely not version-specific)
- Steps: On 0.5.8 or later, on ViperMC HCF, use `/f rally` or `/f home` so the server sets a waypoint, with beams turned on in the Waypoints module.
- Expected: Each waypoint shows a beam from its spot into the sky, as in the 0.5.8 notes and the Waypoints preview.
- Actual: No beam shows on the rally or f home waypoints. Labels and the rest seem to work. It probably affects all server waypoints, not just these two.
- Notes: 0.5.8 fixed beams for servers on Apollo older than 1.2.7, so this may be a different case: a newer Apollo, the older Lunar API (non-Apollo), a waypoint the server marks with no beam, or a render setting hiding it. If the cause isn't clear, set this to `needs info` and say what abcfrosty should check (server, version, settings), and he'll add it.
- Notes: Investigated in 0.5.11, no code shipped. Ruled out the protobuf field shapes, the old Lunar API, a stale schema, the 0.5.8 build, and the GL path, with runtime evidence. A plainly built Apollo 1.3.0 waypoint carries show_beam true and draws a beam here, so the cause is something about ViperMC. Please join ViperMC on 1.8.9, run /f rally, wait 30 seconds, then copy the console line that starts [Samurai] Server plugin channels. Also, four answers. Does the waypoint name show on the top compass bar and its label in the world while the beam is missing, or is nothing of it there. Is Show in world on, since Beams alone does nothing without it. What are Max distance and Opacity, and how far was the rally. Does a beam show on any other server, and does Lunar show one for the same command on ViperMC.

### B-007: Waypoint label text sticks out below its background at small sizes
- Status: fixed
- Version: 1.8.9 (probably both)
- Steps: In the Waypoints module, set the label scale low (for example 50%) and look at a waypoint label in the world.
- Expected: The text sits fully inside its background box at every scale.
- Actual: The bottom of the text goes slightly past the bottom edge of the background.
- Notes: Probably rounding when the label is scaled (the box height or text position isn't scaled the same way as the text, or the padding rounds to 0). Check it at every scale, including below 50% once S-023 lowers the minimum.
- Notes: Fixed in 0.5.11. The label now stops shrinking at the same point its text does, which never draws under 9 screen pixels, so the name and distance stay inside the box from 50 percent up. Covers the far teammate name labels too.

### B-008: Auto text – 1 second delay applies across different keys
- Status: fixed
- Version: both
- Steps: In Auto text (0.5.10), bind two lines to two different keys. Press one key, then the other key right after.
- Expected: Different keys send right away. Only pressing the same key again should wait, and only briefly.
- Actual: There's about a 1 second delay even when pressing a different key, so the cooldown seems to be shared by all keys instead of per key.
- Notes: Requested change: **no cooldown between different keys**, and lower the cooldown for pressing the **same key** again from 1 second to **0.3 seconds**. Still never repeat while a key is held down, so it can't spam. Related: S-012.
- Notes: Fixed in 0.5.11. Keys never shared a wait, so that part of the report was not the cause. The real fix lowered the same key wait to 0.3 seconds. Different keys now fire at once, and a held key still sends once.

### B-009: A 33rd server waypoint never appears (found during the B-006 sweep)
- Status: fixed
- Version: both
- Steps: On a server that sets many Lunar or Apollo waypoints, have more than 32 active at once, for example several faction markers plus a fresh /f rally.
- Expected: New server waypoints appear.
- Actual: The server marker store keeps the oldest 32 and drops the newest, so a 33rd waypoint such as a fresh rally never shows.
- Notes: Found during the B-006 beam sweep. The cap should drop the oldest marker, not the newest, or be raised.
- Notes: Fixed in 0.10.0. Samurai keeps twice as many server waypoints, and a new one always gets a place.

### B-010: Server waypoints in canonical protobuf JSON are ignored (found during the B-006 sweep)
- Status: fixed
- Version: both
- Steps: On a server that sends apollo:json waypoints in canonical protobuf JSON, which uses lowerCamelCase field names.
- Expected: The waypoints show, as they do in Lunar.
- Actual: Samurai reads only the snake_case spelling, so those waypoints are ignored. Real Lunar accepts both.
- Notes: Found during the B-006 beam sweep. Accept both the snake_case and lowerCamelCase field names on apollo:json.
- Notes: Fixed in 0.10.0. Waypoints, teammates and titles are read in both spellings.
