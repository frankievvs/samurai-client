# Suggestions

Feature ideas and improvements for Samurai Client, added by abcfrosty.

**For agents:** newest entries go at the bottom. These are ideas, not orders: check with Frankie
before building one. Mark entries `done` or `declined` once decided.

**No suggestion is ever lost:**
- Never delete an entry or remove its text.
- If something isn't being built right now, set it to `deferred`, not `declined`, and add a short note on why (for example "not now, after the next update"). Use `declined` only when Frankie has said it should never be built.
- Every time you check this file, also look at the `deferred` entries. If one fits the work you're already doing, or is now easy to add, bring it up with Frankie again.
- When presenting suggestions to Frankie, give him the full Idea and Why for each one, not just the title, so the decision is made on the whole suggestion.

**Before acting on a suggestion, check what the client already has:**
- **Already fully exists:** don't rebuild it. Set the status to `done` and add a note saying where it already is.
- **Partly exists:** extend the existing feature with only the missing parts. Don't make a second mod or setting that does the same thing.
- **Overlaps another entry:** handle them together as one change and mention both IDs in the notes.
- **Conflicts with how the client is meant to work:** don't build it. Add a note and raise it with Frankie.

Always add a short `- Notes:` line explaining what you did, so abcfrosty can see what happened.

## Format

```
### S-001: Short title
- Status: open | accepted | deferred | done | declined
- Version: 1.7.10 | 1.8.9 | both | not specified
- Idea: what to add or change
- Why: why it would help
- Notes: what the agent did (optional)
```

## Entries

### S-001: Clips mod – add microphone and desktop audio capture
- Status: accepted
- Version: both
- Idea: The Clips mod currently seems to record only game audio. Add two new audio sources: your microphone, and full desktop (system) audio, such as Discord or music. Each gets its own simple on/off toggle alongside game audio. It needs to work reliably.
- Why: Clips with your voice and the rest of your PC's sound are much more useful for sharing, and the toggles keep both optional.
- Notes: Approved by Frankie. Being built now: Record microphone and Record desktop audio switches in Clips, each with a volume, off by default. Desktop audio leaves out the game's own sound so it is not doubled.

### S-002: Make blurred GUI background optional and customizable
- Status: done
- Version: both
- Idea: The blur behind GUIs is currently always on. Add a toggle to turn it off, and ideally a blur strength setting.
- Why: Some players don't like the blur or want better performance.
- Notes: Already in the client since 0.5.0: Settings has a Menu blur switch and a strength slider.

### S-003: Nametags module (vanilla-style)
- Status: accepted
- Version: both
- Idea: Add a Nametags module that lets you see your own nametag in third person, plus other small vanilla nametag options (for example text shadow, background on/off, opacity).
- Why: A common feature in other PvP clients.
- Notes: Frankie asked for the same thing. Being built now: your own nametag in third person, nicknames for yourself and for other players, with vanilla nametag options.

### S-004: Make settings consistent across all mods (plan for later)
- Status: accepted
- Version: both
- Idea: Go through every mod so similar mods share the same settings. Right now some GUI/HUD mods have a transparency setting and others don't, even though they're all the same kind of mod. Every HUD mod should have the same core options (transparency, background, scale, color, etc.).
- Why: Settings feel uneven and confusing. Frankie is also planning a redesign with a "simple mode" where HUD mods use the Minecraft font and transparent backgrounds, similar to Lunar Client. A consistent settings base makes that redesign easier, so plan both together.
- Notes: Frankie asked for this too. Partly done in 0.5.0: every HUD widget now has a Style section (font, shadow, background, border, radius, padding) and a transparent switch. The simple mode redesign is planned with it.

### S-005: Pack Fixer – pick individual items from any pack
- Status: deferred
- Version: both
- Idea: In the Pack Fixer, let the user add a custom item override: choose a specific item (pickaxe, sword, golden apple, anything) from a specific pack and use it in place of the current one. These picks save to the user's own config of preferred items, and the UI shows them cleanly (for example a grid of item icons with the source pack name).
- Why: Players often like single items from different packs and want to mix them without editing pack files by hand.
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.)

### S-006: Merge the separate armor mods into one Armor mod
- Status: deferred
- Version: both
- Idea: Replace the separate Helmet, Chestplate, Leggings (and Boots) mods with one Armor mod that has per-piece toggles and shared layout options.
- Why: Fewer mods in the list, less clutter, and one place to configure everything.
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.)

### S-007: Redesign the arrow above heads in Team View
- Status: accepted
- Version: both
- Idea: The arrow shown above teammates' heads needs a clean, polished redesign, and it should be customizable (shape or style, size, color, opacity).
- Why: The current arrow looks rough. Related to bug B-002 (arrow color is wrong).
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.) Update: Frankie approved it. Being built with B-002 in the waypoints work: a cleaner arrow with an outline, styles (arrow, chevron, dot), size, color and opacity, and server team colors as an option.

### S-008: Video settings on par with OptiFine (without OptiFine)
- Status: accepted
- Version: both
- Idea: The client doesn't use OptiFine and never will, but its Video Settings should offer a similar level of control. Add the settings OptiFine players expect, built natively: for example detail toggles (clouds, sky, sun/moon, stars, fog, weather, particles), animation toggles, render distance and performance options (smooth FPS, fast render, chunk updates), quality options (mipmaps, anisotropic filtering, antialiasing, connected or better grass), and dynamic lights and zoom if those aren't already client mods. Group them into clear sub-pages (Details, Animations, Quality, Performance) the same way OptiFine does.
- Why: PvP players are used to tuning these settings, and the vanilla menu feels limited by comparison. Related: B-003 (custom pack skies) may fit into the same sky/detail settings work.
- Notes: Frankie asked for OptiFine-level video settings earlier. Planned for the next big update. Custom skies (B-003) come first.

### S-009: Turn off HUD modules directly from GUI edit mode
- Status: accepted
- Version: both
- Idea: In the GUI/HUD edit mode (where you drag modules around), give each module that has an on-screen display a small "X" button, shown on hover or in a corner, that turns the module off right there. Modules without a visual display don't need it. Ideally there's also a quick way to turn a module back on without leaving edit mode, such as a right-click menu or a list of disabled modules.
- Why: Right now you have to leave edit mode and go to the mods menu just to switch a module off, which slows down setting up your HUD.
- Notes: Frankie asked for the same thing. Being built now: an X on each widget in the HUD layout editor (on hover or when selected) switches the module off, Delete does the same, and there is a quick way to bring it back. Locked modules show no X.

### S-010: Skin changer – load a skin by username, with a 3D preview
- Status: accepted
- Version: both
- Idea: In the skin changer, let the user type a Minecraft username and apply that player's current skin (and cape and slim/classic model if available), like Lunar Client does. Fetch it from Mojang's public profile API and cache it. Replace the current 2D preview with a 3D player model that you can rotate with the mouse, and ideally that idles or animates slightly.
- Why: Typing a name is much faster than finding and downloading skin files by hand, and a 3D preview shows what the skin really looks like in game.
- Notes: Frankie approved it. Being built now: a username field that fetches the skin and slim or classic model from Mojang's public API with a cache, and a 3D preview you can drag to rotate that idles. Capes belong to accounts and cannot be copied, so the cape part is not possible.

### S-011: Clips mod – auto clip on kill
- Status: accepted
- Version: both
- Idea: Add one toggle to the Clips mod, "Auto clip on kill". When it's on, a clip saves automatically every time you get a kill. Add one setting for how many seconds before the kill the clip covers, for example a slider from 5 to 60 seconds. That's it: a toggle and a time setting. It reuses the existing clip recording.
- Why: You never miss a good kill because you forgot to press the clip key. It's a small change on top of what Clips already does, and it goes well with S-001 (mic and desktop audio in clips).
- Notes: Frankie approved it. Being built with S-001 in the Clips work: an Auto clip on kill toggle, off by default, and a 5 to 60 second slider. Two kills close together extend one clip instead of saving twice.

### S-012: Auto Text hotkeys – send a chat message or command with one key
- Status: open
- Version: both
- Idea: Add an Auto Text (hotkey) module, the same as Lunar Client's. The user makes a list of entries, each with a keybind and a message or command, for example `/play bedwars_eight_one`, `/p warp`, or `gg`. Pressing the key sends that text in chat once. You can add, edit and remove entries in a simple list. Keys don't fire while a chat box or menu is open, and there's a short cooldown so holding the key doesn't spam.
- Why: This is a standard feature in Lunar that PvP players use all the time (requeueing, party commands, gg). abcfrosty considers it a must-have rather than a nice-to-have, so please treat it as high priority.

### S-013: Zoom module – choose the zoom style (add OptiFine/Lunar-style smooth zoom)
- Status: open
- Version: both
- Idea: Add a "Zoom style" option to the Zoom module with two choices:
  - **Classic (current):** zooms in, and the mouse moves the same as normal.
  - **Smooth (OptiFine/Lunar style):** while zoomed, the camera uses smooth, cinematic-style movement. Looking around slows down and the view keeps gliding for a moment after you stop moving the mouse, like OptiFine's zoom.
  Keep the user's existing zoom settings (key, zoom amount, scroll to zoom, etc.) working with both styles.
- Why: Many players are used to how OptiFine and Lunar zoom feels and prefer it. abcfrosty prefers the smooth style.

### S-014: Chat module – ping sound when your name is mentioned
- Status: open
- Version: both
- Idea: Add a "Mention ping" option to the Chat module, like Lunar's. When a chat message from another player contains your username (IGN), play a ping sound. Use the vanilla Minecraft note/ping sound by default (the one Lunar uses, for example the note block pling), with a volume slider. Optionally highlight the mention in chat. Don't ping on your own messages. If the Chat module already has this, just check it uses the vanilla ping sound and has a volume setting.
- Why: You notice when someone is talking to you, even in busy chat.
