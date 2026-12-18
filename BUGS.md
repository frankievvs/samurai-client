# Bugs

Bug reports for Samurai Client, added by abcfrosty.

**For agents:** newest entries go at the bottom. Work on entries with `Status: open`.
When one is fixed, change its status to `fixed` (or tell abcfrosty) so it isn't picked up again.

## Format

```
### B-001: Short title
- Status: open | in progress | fixed
- Version: 1.7.10 | 1.8.9 | both | not specified
- Steps: how to make it happen
- Expected: what should happen
- Actual: what happens instead
- Notes: anything else (optional)
```

## Entries

### B-001: Waypoints module preview does not work
- Status: open
- Version: not specified
- Steps: Open the Waypoints module settings and use the preview.
- Expected: The preview shows how the waypoint will look.
- Actual: The preview doesn't work.

### B-002: Arrow color customization in the Team Color mod is wrong
- Status: open
- Version: not specified
- Steps: In the Team Color mod, change the arrow color.
- Expected: The arrow shows the color you picked.
- Actual: The arrow color comes out wrong.
- Notes: The arrow itself also needs a redesign, see S-007.

### B-003: Custom skies from texture packs don't show
- Status: open
- Version: not specified
- Steps: Load a resource pack that includes a custom sky.
- Expected: The pack's sky shows in-game.
- Actual: The default sky shows instead.
- Notes: Possibly a missing setting (or missing custom-sky support) that keeps pack skies from applying. If it's a setting, it should be on by default or easy to find.
