# Suggestions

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

Feature ideas and improvements for Samurai Client, added by abcfrosty.

**Statuses:** `on hold, do not build` means the entry is not finished and must not be worked on here. The
status it had before is in brackets. Finished entries keep their old status.

## Format

```
### S-001: Short title
- Status: on hold, do not build | open | accepted | deferred | done | declined | needs check
- Version: 1.7.10 | 1.8.9 | both | not specified
- Idea: what to add or change
- Why: why it would help
- Notes: what the agent did (optional)
```

## Earlier list (sent directly to Frankie, Dec 17, 2026)

abcfrosty's first list, sent to Frankie before these files existed, logged here so nothing is lost.
It is the oldest batch, which is why it sits above the numbered entries. IDs are `S-E##` so the
main S-### numbers stay the same.

**For agents:** this section is closed too. See the notice at the top of this file.

### S-E01: Lunar API support, tested and working
- Status: done
- Version: both
- Idea: Support the Lunar Client API, so servers that use Lunar API features (waypoints, team view, cooldowns, notifications, etc.) work in Samurai the same way they do in Lunar. Test it on real servers.
- Why: Listed as "needed". Servers built around Lunar should just work.
- Notes: Works since 0.5.x. Frankie confirmed Lunar features work on real servers. Samurai speaks both Apollo and the older Lunar API (waypoints, team view, cooldowns, notifications and more).

### S-E02: Centered pause menu
- Status: done
- Version: both
- Idea: Center the pause menu layout.
- Why: Listed as "needed".
- Notes: The pause menu is centered. A toggle brings back the vanilla one (see S-E10).

### S-E03: Inventory stays centered when potion effects are active
- Status: done
- Version: both
- Idea: In vanilla, active potion effects push the inventory to the side. Keep the inventory centered, with the effects shown elsewhere.
- Why: Listed as "needed".
- Notes: The inventory stays centered while potion effects are active.

### S-E04: Scoreboard mod, fully customizable like Lunar
- Status: done
- Version: both
- Idea: A Scoreboard mod with Lunar-level options: position, scale, background and opacity, hide the red numbers, text shadow, title options, etc.
- Why: Listed as "needed".
- Notes: A Scoreboard module with position, scale, background, opacity and style options has been in the client since 0.5.0.

### S-E05: Zoom – toggle whether your hand shows while zoomed
- Status: done
- Version: both
- Idea: An option in the Zoom module to show or hide your hand while zoomed. Related: S-013 (zoom style).
- Why: Listed as "needed".
- Notes: The Zoom module has a Show hand while zoomed switch.

### S-E06: Improved video settings like OptiFine
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Same as S-008.
- Why: Listed as "needed".
- Notes: Same as S-008.

### S-E07: Transparency, background color and font options for all mods
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Same as S-004 (0.5.0 added a Style section to HUD widgets).
- Why: Listed as "needed".
- Notes: Same as S-004. The Style section is in since 0.5.0; the rest is tracked there.

### S-E08: Settings set up properly, with every option each feature needs
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Every mod has a complete, consistent set of settings. Same as S-004.
- Why: Listed as "needed".
- Notes: Same as S-004.

### S-E09: Lunar-style look by default (cleaner, transparent, less busy than Badlion)
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Make the default look clean, transparent and simple, like Lunar, rather than the heavier Badlion style. Same direction as the "simple mode" redesign in S-004.
- Why: Listed as "needed".
- Notes: Same as S-004.

### S-E10: Option to use the vanilla pause menu
- Status: done
- Version: both
- Idea: A toggle to switch back to the default Minecraft pause menu.
- Why: Listed as "needed".
- Notes: Settings has a switch to use the vanilla pause menu.

### S-E11: Use crosshairs and hearts from any pack
- Status: done
- Version: both
- Idea: A mod that takes the crosshair and hearts from any installed pack and applies them no matter which packs are enabled. Related: S-005 (Pack Fixer items).
- Why: Listed as "ambitious". abcfrosty thinks it would be very good if it works seamlessly.
- Notes: The Pack mixer module takes the crosshair, hearts, particles or sky from any installed pack, whatever packs are enabled.

### S-E12: Use skies from any pack
- Status: done
- Version: both
- Idea: The same idea as S-E11 for skies: pick a sky from one pack and use it with any other packs. Builds on the custom sky support from B-003.
- Why: Listed as "ambitious".
- Notes: The Pack mixer's sky pick works since 0.5.6, with custom skies from B-003.

### S-E13: Use particles from any pack
- Status: done
- Version: both
- Idea: The same idea as S-E11 for particles, so you can mix parts you like from different packs.
- Why: Listed as "ambitious".
- Notes: The Pack mixer can take particles from any pack.

### S-E14: Ping system for friends and faction members on the client
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Middle-click a spot to ping it, like Fortnite. Other Samurai users in your party or faction on the same server get a temporary waypoint there and a short client-side chat message.
- Why: Listed as "ambitious".
- Notes: Frankie asked for a ping system in his own list, so it is approved. Not built yet. It is planned after the current work.

### S-E15: Custom mod API – users make their own features without the source code
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: **A way for users to make their own custom features for Samurai without ever needing the client's source code.** Someone writes a mod (for example, with AI help), drops the file in a `mods` folder or adds it from the launcher, and it just works:
  - It shows up in the mod list like any built-in mod, with an on/off switch.
  - It gets its own settings page, built from simple settings it declares (toggle, slider, color, keybind, text, dropdown). The mod's author fully decides which settings the mod has, and can add, change or remove them in later versions without breaking saved configs.
  - The author also controls how the mod looks: its settings page layout (sections, order, labels, descriptions) and how its on-screen display is drawn. By default it uses the client's own UI style so it fits in, but it can be customized.
  - If it draws something on screen, it shows up in the HUD editor and can be moved, scaled and styled like other HUD mods, including the shared style options (transparency, background, font) from S-004.
  - Making one should be simple, not confusing: a small, stable set of hooks (render HUD, tick, key press, chat message, settings), plus one short guide and a ready-to-copy example mod that someone could hand to an AI to build their own.
  - **Keep the first version small (no extra work for Frankie):**
    1. Build only the loader, the hooks and settings above, and **one sample mod** (for example a simple HUD text mod with a couple of settings).
    2. Test that the sample mod loads, shows in the mod list and HUD editor, and its settings save. If it works, it's done. Write the "how it works" note here.
    3. Nothing else is needed for v1: no mod store, no auto-updater, no submission system. abcfrosty builds and tests his own mods from there.
  - **Later, only if Frankie wants it: adding user-made mods to the client.** abcfrosty keeps his mods in their own GitHub repo. If Frankie likes one, he can bundle it with the client or list it, and abcfrosty pushes updates to that repo. Frankie only decides yes or no, and doesn't write any code. Don't build any of this until Frankie asks for it.
  - Safety: only load mods the user added themselves, show a clear warning that custom mods run code on their PC, and let Frankie decide what mods are allowed to do, so it can't be used for cheats like reach or autoclickers that get players banned.
- Why: This is the ideal setup. Players can build the niche features they want without asking Frankie for the source or waiting for him to add them. Frankie's code stays private and unchanged, so nobody's work clashes. Lunar and Badlion don't offer this, so it would set Samurai apart. abcfrosty rates this very highly.
- Notes for the agent: This is the one item in the earlier list that probably **isn't built yet**, and it's Frankie's call whether to build it. When you bring it to Frankie, show him the full Idea and Why above, not just the title. If it gets built, write back here how it actually works (where mod files go, how to load one, and where the guide and example mod are), so abcfrosty can start making mods straight away.
- Notes: Frankie asked for a mod API in his own list, so it is approved. Not built yet. When it is built, how it works (where mod files go, how to load one, the guide and the example mod) will be written here.

### S-E16: Voice chat
- Status: done
- Version: both
- Idea: Built-in voice chat between Samurai users.
- Why: Listed under "extras".
- Notes: Proximity voice chat between Samurai players is being built now.
- Notes: Shipped in 0.5.8.

### S-E17: Clipping feature
- Status: done
- Version: both
- Idea: Save clips of gameplay. This probably already exists as the Clips mod. Related: S-001, S-011.
- Why: Listed under "extras".
- Notes: The Clips module saves clips. S-001 (mic and desktop audio) and S-011 (auto clip on kill) are being added.

### S-E18: Better screenshots
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: An improved screenshot feature. Frankie said this was already planned.
- Why: Listed under "extras".
- Notes: Partly done. Chat has a copy button under each saved screenshot. A screenshot gallery is planned.

## Entries

### S-001: Clips mod – add microphone and desktop audio capture
- Status: done
- Version: both
- Idea: The Clips mod currently seems to record only game audio. Add two new audio sources: your microphone, and full desktop (system) audio, such as Discord or music. Each gets its own simple on/off toggle alongside game audio. It needs to work reliably.
- Why: Clips with your voice and the rest of your PC's sound are much more useful for sharing, and the toggles keep both optional.
- Notes: Approved by Frankie. Being built now: Record microphone and Record desktop audio switches in Clips, each with a volume, off by default. Desktop audio leaves out the game's own sound so it is not doubled.
- Notes: Shipped in 0.5.8.

### S-002: Make blurred GUI background optional and customizable
- Status: done
- Version: both
- Idea: The blur behind GUIs is currently always on. Add a toggle to turn it off, and ideally a blur strength setting.
- Why: Some players don't like the blur or want better performance.
- Notes: Already in the client since 0.5.0: Settings has a Menu blur switch and a strength slider.

### S-003: Nametags module (vanilla-style)
- Status: done
- Version: both
- Idea: Add a Nametags module that lets you see your own nametag in third person, plus other small vanilla nametag options (for example text shadow, background on/off, opacity).
- Why: A common feature in other PvP clients.
- Notes: Frankie asked for the same thing. Being built now: your own nametag in third person, nicknames for yourself and for other players, with vanilla nametag options.
- Notes: Shipped in 0.5.8.

### S-004: Make settings consistent across all mods (plan for later)
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Go through every mod so similar mods share the same settings. Right now some GUI/HUD mods have a transparency setting and others don't, even though they're all the same kind of mod. Every HUD mod should have the same core options (transparency, background, scale, color, etc.).
- Why: Settings feel uneven and confusing. Frankie is also planning a redesign with a "simple mode" where HUD mods use the Minecraft font and transparent backgrounds, similar to Lunar Client. A consistent settings base makes that redesign easier, so plan both together.
- Notes: Frankie asked for this too. Partly done in 0.5.0: every HUD widget now has a Style section (font, shadow, background, border, radius, padding) and a transparent switch. The simple mode redesign is planned with it.

### S-005: Pack Fixer – pick individual items from any pack
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: In the Pack Fixer, let the user add a custom item override: choose a specific item (pickaxe, sword, golden apple, anything) from a specific pack and use it in place of the current one. These picks save to the user's own config of preferred items, and the UI shows them cleanly (for example a grid of item icons with the source pack name).
- Why: Players often like single items from different packs and want to mix them without editing pack files by hand.
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.) Update (abcfrosty): moved back to open and ready for Frankie to decide again. It should be simple: the Pack mixer already takes crosshair, hearts, sky and particles from any pack, so this extends that to individual items (weapons, tools, food, etc.) with a slightly reworked display (an item grid showing the source pack). Please show Frankie the full Idea and Why.

### S-006: Merge the separate armor mods into one Armor mod
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Replace the separate Helmet, Chestplate, Leggings (and Boots) mods with one Armor mod that has per-piece toggles and shared layout options.
- Why: Fewer mods in the list, less clutter, and one place to configure everything.
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.) Update (abcfrosty): moved back to open and ready for Frankie to decide again. Please show him the full Idea and Why.

### S-007: Redesign the arrow above heads in Team View
- Status: done
- Version: both
- Idea: The arrow shown above teammates' heads needs a clean, polished redesign, and it should be customizable (shape or style, size, color, opacity).
- Why: The current arrow looks rough. Related to bug B-002 (arrow color is wrong).
- Notes: Frankie passed on this one for now. It can come back later. (Changed from declined to deferred because it was only skipped for now.) Update: Frankie approved it. Being built with B-002 in the waypoints work: a cleaner arrow with an outline, styles (arrow, chevron, dot), size, color and opacity, and server team colors as an option.
- Notes: Shipped in 0.5.8.

### S-008: Video settings on par with OptiFine (without OptiFine)
- Status: on hold, do not build (was: accepted)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: The client doesn't use OptiFine and never will, but its Video Settings should offer a similar level of control. Add the settings OptiFine players expect, built natively: for example detail toggles (clouds, sky, sun/moon, stars, fog, weather, particles), animation toggles, render distance and performance options (smooth FPS, fast render, chunk updates), quality options (mipmaps, anisotropic filtering, antialiasing, connected or better grass), and dynamic lights and zoom if those aren't already client mods. Group them into clear sub-pages (Details, Animations, Quality, Performance) the same way OptiFine does.
- Why: PvP players are used to tuning these settings, and the vanilla menu feels limited by comparison. Related: B-003 (custom pack skies) may fit into the same sky/detail settings work.
- Notes: Frankie asked for OptiFine-level video settings earlier. Planned for the next big update. Custom skies (B-003) come first.

### S-009: Turn off HUD modules directly from GUI edit mode
- Status: done
- Version: both
- Idea: In the GUI/HUD edit mode (where you drag modules around), give each module that has an on-screen display a small "X" button, shown on hover or in a corner, that turns the module off right there. Modules without a visual display don't need it. Ideally there's also a quick way to turn a module back on without leaving edit mode, such as a right-click menu or a list of disabled modules.
- Why: Right now you have to leave edit mode and go to the mods menu just to switch a module off, which slows down setting up your HUD.
- Notes: Frankie asked for the same thing. Being built now: an X on each widget in the HUD layout editor (on hover or when selected) switches the module off, Delete does the same, and there is a quick way to bring it back. Locked modules show no X.
- Notes: Shipped in 0.5.5.

### S-010: Skin changer – load a skin by username, with a 3D preview
- Status: done
- Version: both
- Idea: In the skin changer, let the user type a Minecraft username and apply that player's current skin (and cape and slim/classic model if available), like Lunar Client does. Fetch it from Mojang's public profile API and cache it. Replace the current 2D preview with a 3D player model that you can rotate with the mouse, and ideally that idles or animates slightly.
- Why: Typing a name is much faster than finding and downloading skin files by hand, and a 3D preview shows what the skin really looks like in game.
- Notes: Frankie approved it. Being built now: a username field that fetches the skin and slim or classic model from Mojang's public API with a cache, and a 3D preview you can drag to rotate that idles. Capes belong to accounts and cannot be copied, so the cape part is not possible.
- Notes: Shipped in 0.5.7. Since 0.8.0 it also works in a world, not only on the title screen.

### S-011: Clips mod – auto clip on kill
- Status: done
- Version: both
- Idea: Add one toggle to the Clips mod, "Auto clip on kill". When it's on, a clip saves automatically every time you get a kill. Add one setting for how many seconds before the kill the clip covers, for example a slider from 5 to 60 seconds. That's it: a toggle and a time setting. It reuses the existing clip recording.
- Why: You never miss a good kill because you forgot to press the clip key. It's a small change on top of what Clips already does, and it goes well with S-001 (mic and desktop audio in clips).
- Addition (abcfrosty, added after approval): add a toggle "Save kill clips in a separate Kills folder", on by default. When it's on, auto clips from kills go into a `Kills` subfolder inside the clips folder, so they're kept apart from clips saved by hand. If the client has a clips list or gallery, let it filter by Kills or All. Name each kill clip after who you killed, with the date and time so names never clash, for example `Kills/2026-12-18_21-40_killed-Notch.mp4`. If two kills are merged into one clip, list both names. Please fold this into the Clips work already in progress.
- Notes: Frankie approved it. Being built with S-001 in the Clips work: an Auto clip on kill toggle, off by default, and a 5 to 60 second slider. Two kills close together extend one clip instead of saving twice.
- Notes: Shipped in 0.5.8.

### S-012: Auto Text hotkeys – send a chat message or command with one key
- Status: done
- Version: both
- Idea: Add an Auto Text (hotkey) module, the same as Lunar Client's. The user makes a list of entries, each with a keybind and a message or command, for example `/play bedwars_eight_one`, `/p warp`, or `gg`. Pressing the key sends that text in chat once. You can add, edit and remove entries in a simple list. Keys don't fire while a chat box or menu is open, and there's a short cooldown so holding the key doesn't spam.
- Why: This is a standard feature in Lunar that PvP players use all the time (requeueing, party commands, gg). abcfrosty considers it a must-have rather than a nice-to-have, so please treat it as high priority.
- Notes: Frankie approved it. Being built now as its own module: a list of keybinds that each send a message or command once, blocked while chat or a menu is open, with a short cooldown.
- Notes: Shipped in 0.5.10. The Auto text module holds up to 16 keybinds, each sends a message or command once per press. Keys don't fire while chat or a menu is open, with a one second cooldown. Key clash warnings show.

### S-013: Zoom module – choose the zoom style (add OptiFine/Lunar-style smooth zoom)
- Status: done
- Version: both
- Idea: Add a "Zoom style" option to the Zoom module with two choices:
  - **Classic (current):** zooms in, and the mouse moves the same as normal.
  - **Smooth (OptiFine/Lunar style):** while zoomed, the camera uses smooth, cinematic-style movement. Looking around slows down and the view keeps gliding for a moment after you stop moving the mouse, like OptiFine's zoom.
  Keep the user's existing zoom settings (key, zoom amount, scroll to zoom, etc.) working with both styles.
- Why: Many players are used to how OptiFine and Lunar zoom feels and prefer it. abcfrosty prefers the smooth style.
- Notes: Frankie approved it. Being built now: a Zoom style choice, Classic or Smooth, where Smooth uses cinematic camera smoothing while zoomed and restores your own camera setting after. The existing Smooth zoom setting only eases the zoom in and out.
- Notes: Shipped in 0.5.10. A Zoom style choice: Classic or Smooth camera. Smooth gives the OptiFine and Lunar feel where looking glides while zoomed, and your own cinematic camera setting is restored after.

### S-014: Chat module – ping sound when your name is mentioned
- Status: done
- Version: both
- Idea: Add a "Mention ping" option to the Chat module, like Lunar's. When a chat message from another player contains your username (IGN), play a ping sound. Use the vanilla Minecraft note/ping sound by default (the one Lunar uses, for example the note block pling), with a volume slider. Optionally highlight the mention in chat. Don't ping on your own messages. If the Chat module already has this, just check it uses the vanilla ping sound and has a volume setting.
- Why: You notice when someone is talking to you, even in busy chat.
- Addition (abcfrosty, added after approval): make the highlight a **custom color you pick for your name**, like Lunar. Wherever your username appears in chat, it's drawn in that color (with an optional bold), so your name always stands out. Add a color picker (with chroma if the client has it), and an option to color your name only in mentions or everywhere in chat. Please fold this into the Mention ping work already in progress.
- Notes: Frankie approved it. Being built now: a Mention ping option in the Chat module with the vanilla note block pling, a volume slider and an optional highlight. It never pings on your own messages.
- Notes: Shipped in 0.5.10. The Chat module's Mention ping plays the vanilla note pling when someone else's message has your name, with a volume slider and an optional highlight. Never pings on your own messages. (abcfrosty: the custom name color part of the addition above isn't in 0.5.10, so it moved to S-026.)

### S-015: Sky picker – move skies out of the Pack mixer into the Custom skies module, with a preview grid and time-of-day modes
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Build on the Custom skies module from 0.5.6 (B-003) and move sky picking there from the Pack mixer, so all sky options live in one place.
  - **Understands packs with many skies.** Some packs have one sky, some have a day sky and a night sky, and sky-only packs can have 80+ skies, each set to a different time of day (OptiFine `sky/world0/skyN.properties` with fade times). Read all of them and know which time each one belongs to.
  - **Grid view with real previews.** Show every sky from every installed pack as a proper preview tile (a rendered view of the sky, not a tiny icon), grouped by pack, with the time of day on each tile. Clicking a tile shows a bigger preview you can look around in.
  - **Sky modes:**
    - **Follow the pack:** use the pack's own day/night cycle and fade times, as the pack author intended.
    - **Time-locked:** pick one sky and keep it all the time.
    - **Custom cycle:** pick skies (even from different packs) for day, sunset, night and sunrise, and they fade between each other as the time changes.
  - The Pack mixer can keep a shortcut that opens this, so nothing is lost for people who already use it.
  - **Fast loading is a must.** Big sky packs (80+ skies) currently take ages to load. Make them feel instant:
    - Scan packs and build the sky list and preview thumbnails once, in the background (for example in the Rust launcher side, if that's where pack scanning can run), then cache them on disk so later opens are instant. Only rebuild a pack's cache when the pack file changes.
    - The grid loads small cached thumbnails first and fills in as you scroll, without freezing the game.
    - Only load full-size sky textures to the GPU for the skies actually in use (the current one and the next one in the cycle), not all 80 at once.
- Why (fast loading): Without it, a picker for huge sky packs would be too slow to enjoy, and loading every sky at once would also hurt FPS and memory.
- Why: Right now there's no real way to see what skies a pack has, especially packs with many skies. A preview grid and simple modes make it easy to find and use the sky you actually want. Related: B-003, S-E12.

### S-016: Weather changer – set the weather, not just hide it
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: The Weather changer module can currently only hide weather. Let it set the weather on your client, whatever the server's real weather is:
  - **Modes:** Server (default, no change), Clear (same as the current hide option), Rain, Thunderstorm (rain with sky darkening and lightning flashes), and Snow.
  - **Any biome:** the chosen weather shows everywhere, so you can have snow in a desert or rain in a snowy biome. Snow uses the vanilla snowfall look, and rain uses vanilla rain, including splashes and sound.
  - Optional: a strength slider (light to heavy) and a toggle for weather sounds.
  - It's client-side only and visual only: it doesn't change anything on the server or for other players.
- Why: A weather changer should let you choose your weather, not just switch it off. Players like setting a mood (snow, storms) for screenshots, clips and just playing.

### S-017: "Apply to all" for module styles
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: In a module's Style section, add an "Apply to all modules" button that copies its style (font such as the Minecraft font, transparent background, background color, text color, shadow, border, etc.) to every HUD module in one click.
  - Show a confirmation first ("Apply this style to all X modules?") so nobody does it by accident, ideally with Undo afterwards like the HUD editor's.
  - Optional checkbox: "Also use this style for new modules", so modules added later (including custom mods from S-E15) start with the same look.
  - Optionally choose which parts to copy (only font, only colors, everything).
- Why: Setting up a consistent look one module at a time takes forever. This makes the Lunar-style simple look (S-004) one click. Related: S-004, S-E09.

### S-018: Pack mixer – add armor, and redesign the layout with categories
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Add **armor** to the Pack mixer (pick the armor look from any pack, ideally per armor type: leather, chain, iron, gold, diamond), and redesign the Pack mixer so it can grow.
  - The current side-by-side list works for a few things (crosshair, hearts, sky, particles), but it won't scale once items (S-005), armor and more are added.
  - Use categories, for example tabs or a sidebar: Crosshair, Hearts/HUD, Sky, Particles, Armor, Items (weapons, tools, food, …), with a preview grid in each one showing what each pack offers and which pack it comes from.
  - **Live previews that show each thing the way it really looks in game**, not just a flat texture:
    - **Particles:** play the crit and sharpness (and other) particles bursting on a sample target, the same as a real hit.
    - **Fire:** show the burning overlay on screen, and fire on a sample block or player.
    - **Armor:** a small 3D player wearing the armor that you can turn (the 3D skin preview from 0.5.7 could be reused).
    - **Items:** the item held in a hand and shown in the hotbar, including the enchant glint.
    - **Crosshair and hearts:** shown on a sample HUD over a game background.
    - **Sky:** see S-015.
    - Previews should be light: render them only when visible, and reuse the fast loading and caching from S-015.
  - **More categories (addition from abcfrosty), only if they fit without a lot of extra work:**
    - **Sounds:** hit, bow, XP orb, eating and other sounds from any pack, each with a play button to hear it.
    - **GUI:** inventory, hotbar, buttons and container textures from any pack.
    - **Font:** use one pack's font with another pack's textures.
  - **Keep it simple to use.** The Pack mixer should feel like a clean pack builder, not an overwhelming menu: sensible defaults, categories and previews do the work. If a category would add a lot of complexity, leave it for later and note why.
  - **Agent: you know the code and UI best. Think it through and pick the cleanest layout.** The goal is that it stays simple to use with many categories and many packs.
- Why: Mixing parts from different packs is one of the client's best features, and armor is one of the most wanted parts. A categorized layout keeps it easy to use as more gets added. Related: S-005 (items, same Pack mixer), S-015 (sky picker).

### S-019: Coordinates module – horizontal layout option
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Add a Layout setting to the Coordinates module: **Vertical** (current: X, Y and Z on separate lines) or **Horizontal** (all on one line, for example `X: 120  Y: 64  Z: -340`), like Lunar. Any extra lines the module shows (direction, biome, etc.) should follow the same layout or sit at the end of the line.
- Why: Lunar has it, and many players prefer a compact one-line coordinates display that takes up less screen space.

### S-020: Item counter module (like Lunar)
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: A HUD module that counts how many of chosen items you have in your inventory, like Lunar's item counter.
  - **Default:** Instant Health II splash potions, so it works as a pot counter straight away.
  - **Add as many items as you want:** pick any item (pearls, golden apples, arrows, steak, other potion types, etc.) from a list or by holding it and pressing "Add held item". Potions should be told apart by effect and level, for example Health II splash vs. Speed II.
  - **Two display styles, per module:**
    - **Text:** for example `17 Pots`, or `Pearls: 8`.
    - **Icon:** the item's inventory icon with the count in its bottom-right corner, like a hotbar slot.
  - Layout for several items: a horizontal or vertical row, and optionally hide items you have none of.
  - Uses the shared Style options (S-004) so it matches other HUD mods. If the client already has a pot or item counter, extend it instead of making a second one.
- Why: A pot counter is standard in every PvP client and essential in fights. Making it work for any item covers pearls, gapples and more in one module.

### S-021: Discord status (Rich Presence)
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Show Samurai in the player's Discord status, for example "Playing Samurai Client – ViperMC" with the client logo, the Minecraft version and time played. A toggle to turn it off, plus options for what to show (server name on or off, so players can hide where they play).
- **Agent: ask Frankie how he wants this before building.** For example: what text and images to show, whether to show the server name by default, whether to add a "Download Samurai" button that links to the client, and whether it should run from the launcher or the game.
- Why: Lunar and Badlion have it. It's free advertising for the client every time someone plays.

### S-022: Item scale and held item position
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Like Lunar's item scale options: change the size of the item in your hand (for example a smaller sword), and optionally move it (left/right, up/down, forward/back). Optionally scale dropped items in the world too. Keep the old animations working with it.
- Why: Many PvP players prefer a smaller held item so it blocks less of the screen.

### S-023: Waypoints – let label scale go below 50%
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: The Waypoints label scale slider stops at 50%. Let it go lower, for example down to 10–25%, so labels can be small and subtle.
- Why: At 50% labels can still be bigger than some players want, especially with many waypoints on screen.

### S-024: Waypoints – ground marker, and full Lunar waypoint parity
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Add Lunar's ground marker: a flat circle drawn on the ground at the waypoint's exact center, in the waypoint's solid color (not glowing), so you can see precisely where it is when you get close. Settings: on/off, size and opacity.
  - While doing this, compare the Waypoints module with Lunar's waypoints feature by feature (beam, ground marker, label options, distance, icons, fade when close, etc.) and add anything missing, so it reaches full parity.
- Why: Beams show where a waypoint is from far away, but the ground marker shows the exact spot up close. With HCF waypoints like `/f focus` and `/f rally`, knowing the exact spot matters.

### S-025: Personal waypoints (make your own, like Lunar)
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Right now there are only server-sent waypoints. Add your own waypoints, like Lunar:
  - **Create key** (default: **N**): opens a small popup with your current coordinates filled in, plus a name field and a color picker. Save, and the waypoint appears with the same beam, label and ground marker (S-024) as server waypoints.
  - **Waypoints menu key** (default: **M**): a list of all your waypoints where you can edit the name, color and coordinates, show or hide, and delete. Filter by dimension (Overworld, Nether, End).
  - Waypoints are saved per server (and per world in singleplayer) and per dimension, so they only show where they belong. They stay between sessions.
  - Optional: a "death waypoint" set automatically where you last died.
- Why: Personal waypoints are a core feature in Lunar and Badlion, and needed for marking bases, loot, raid targets and so on. Related: S-024, B-006.

### S-026: Chat – pick your own color for your name
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: Split out from S-014, where it was added after approval but not shipped in 0.5.10 (0.5.10 marks your name in fixed bold yellow). Let the user pick the color for their name in chat, like Lunar: a color picker (with chroma if the client has it), bold on or off, and a choice to color your name only in mentions or everywhere it appears in chat.
- Why: Your name always stands out in a color you like, which is a standard Lunar option. Related: S-014.

### S-027: Distant terrain (LODs) – keep rendering chunks you've already seen, like Voxy
- Status: on hold, do not build (was: open)
- **STOP: claimed by abcfrosty, who is building this separately. Agents: do not build, continue or suggest this.**
- Version: both
- Idea: A Samurai version of Voxy / Distant Horizons-style LODs (Frankie knows this feature). Every chunk the client has already loaded gets saved locally as a simplified, low-detail copy. Past the normal render distance, those saved chunks keep drawing as LODs, so the view goes far beyond what the server sends, with no extra load on the server.
  - Only uses chunks the player has actually seen. It never asks the server for more and never shows anything new, so it's a visual feature, not an advantage. Far terrain is a snapshot and can be out of date.
  - Settings: on/off, LOD distance, detail level, a disk cache limit, and clear cache (per server and per world, and per dimension).
  - It must be fast: build and save LODs in the background, draw them in big batched meshes, and fade them in so FPS stays high on 1.8.9 and 1.7.10.
- Why: Huge view distances make the game look amazing for screenshots, clips and just playing, and keeping already-seen terrain is the cheap way to get them on a server.

