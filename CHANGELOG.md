# Changelog

## v0.4.5 — Fixed airborne cars, audio and video options

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### Fixes
- **Cars floating in the air or missing their bodies in menus after a race:** The game was loading some vehicles twice, leaving the first copy stuck on screen. Now, only the most recent load is used to assemble the vehicle.
- **GPU crashes between races:** Resources still being used by the lighting system were being destroyed too early. They are now kept alive for as long as they are needed.
- **Memory safeguards** against invalid geometry and corrupted matrices after races. If anything still looks wrong or the game crashes, please send the launcher report (**View Log**).
- **Music not resuming** after opening an equipment crate: Music now resumes automatically within 20 seconds.

### New Features
- **Audio Device:** Choose where the game plays audio in the Audio settings and pause menu, with an additional **Bluetooth audio delay** adjustment.
- **Display Device:** If you have multiple monitors, choose which one the game launches on.
- **Separate launcher logs** organized into tabs, with filtering.
- **Smaller splash screen** that disappears as soon as the game finishes loading.
- **Notifications:** Opacity now only affects the background; text remains crisp and readable.

## v0.4.4 — More stable race endings and visual fixes

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### Fixes
- **Crashes after multiple races:** At the end of a race, the game could sometimes read invalid data and crash. That operation is now discarded, allowing the game to continue; a warning is recorded in the log. Drawing elements with invalid positions are also ignored instead of appearing in random places on screen. **If the game still crashes, please send the launcher report** (View Log), as the log now indicates where the issue occurred.
- **GPU memory errors** now record how much memory and paging file space was available, helping investigate issues on AMD GPUs.
- **Image flickering with FSR and DLSS** fixed: frame displacement now correctly follows the upscaler.
- **Vehicle and character shadows** fixed during races.
- **Menu edge flickering** fixed.
- **Main menu header and footer** now appear correctly when **Skip Intro** is enabled.
- **Screenshots (F11):** Screenshots are now saved in the `captures` folder. The **Delete Screenshots** button (View Log) frees up disk space, since screenshots can take up quite a bit of room.

### Online
- **Notice:** Online multiplayer is an **experimental feature**, and hosting directly through your router can be unstable (each ISP has its own port restrictions). For most players, the easiest solution is **Radmin VPN** (free, with no player limit). When connected to it, you **do not need to enable "Open Router Port."** Crashes and disconnections may still occur while remaining issues are being fixed.

### Thanks
- Thanks to everyone who submitted reports and screenshots after races. They helped identify where the game was crashing.

## v0.4.3 — Achievements, in-game LAN lobbies and faster preparation

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **Achievements** in the launcher (new tab), main menu and pause menu: overall progress, a progress bar for each achievement, and filters for all, completed and incomplete achievements. The list appears after launching the game once with your profile.
- **Notification position and appearance** (screen corners, solid or transparent) in Settings.
- **Custom notification designs:** Music appears in a capsule with album artwork, achievements appear in a card using the trophy's color, and players joining or leaving a lobby appear in a small pill in the bottom-right corner.
- In the Playlist tab, **music notifications** and **in-game notifications** can be enabled or disabled separately.
- **Legal disclaimer screen** immediately after clicking PLAY, while the game loads.
- **Experimental** (Profiles tab, per profile): **1/10 Challenges and Ranked**. Challenge requirements are reduced to one-tenth, and Ranked progression is based on regular races, one division at a time. When disabled, the original requirements are restored. Previously completed rewards remain unlocked.

### Online
- **Quick Play** opens a menu showing LAN lobbies, options to create a lobby, and **Join Using Copied IP**. The host can use **Copy My IP**.
- The launcher's Online tab now only contains the options to enable online mode and open a router port (the IP field has been removed).
- Only actual players are displayed in lobbies, without bot names.
- Players joining a lobby are taken to the **event screen**, which displays the player list. The host is responsible for starting the match.
- The lobby banner at the top of the screen automatically disappears after a few seconds.
- **Can't play over the internet through your router/modem?** Use **Radmin VPN**: everyone joins the same Radmin network, and the lobby appears as if it were on a local network.

### Thanks
- **Noob** and **Daemon** for testing online multiplayer.

### Fixes
- **Challenges** (player cards) can now be completed and unlocked again: level, medals, wins, vehicles, classes, characters, modes, social and Superstar. Level challenges count immediately, including for levels already reached. Medal and win challenges count starting with subsequent races. Ranked progression only works when the experimental option (under New Features) is enabled; the season is still unavailable.
- **F11** (bug capture) now records two consecutive frames to help investigate flickering.
- **Invisible cars** in the garage and rewards after a race: a drawing element containing invalid data was preventing the rest of the list from being rendered.
- **Copied saves** from another folder: the launcher now uses the copied profile instead of starting a new one.
- Two crash causes (the MVP screen and during races) are now contained.
- **Faster shader preparation.**
- Focus is now transferred to the game window before the launcher minimizes.

## v0.4.2 — Online teams, clearer lobbies, PlayStation 4 support and crash containment

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### Online
- **Online card on the Play screen:** When online mode is enabled in the launcher, this card replaces Ranked (whose servers are no longer available). The host opens the card, waits for friends to join and starts the race.
- **Team Selection:** Each player can switch teams using **R3** (right stick click) or **F7** in menus. Previously, everyone was automatically assigned to the host's team.
- **Real player names in team lists** on the match setup screen, replacing bot names.
- **Lobby banner at the top of the screen:** Displays the player count and your team. Players joining, leaving or switching teams appear in a notification card without requiring confirmation.
- **Ping:** During races, an indicator in the corner displays your connection quality.
- **LAN lobby list** in the launcher's **Online** tab, showing players, race progress and ping.
- **Open Router Port** (UPnP, disabled by default), allowing friends to join over the internet. Players joining your lobby over the internet can see your IP address.
- Everyone in the lobby must be running version 0.4.2 for team selection to work.

### Fixes
- Crashes and freezes that occurred **after races** are now contained at additional points.
- **Game freezing on first launch** ([issue #17](https://github.com/defaultdotcfg/rushlauncher/issues/17)): The game now attempts to recover automatically after being stuck for 12 seconds.
- If Windows resets the GPU driver, the game now explains what happened and closes instead of crashing without an explanation.
- Error reports are smaller and focus on the relevant failure.

### New Features
- **DualShock 4 (PS4) over USB**, detected directly like the DualSense. This has not yet been tested with a physical controller.
- **Discord Rich Presence** now displays the current screen, mode, track, vehicle and scoreboard.
- **Support** section in the launcher, with shortcuts to GitHub, Discord and Ko-fi.

### Known Issues
- **Deformed or missing cars and crashes after several races** ([#18](https://github.com/defaultdotcfg/rushlauncher/issues/18), [#19](https://github.com/defaultdotcfg/rushlauncher/issues/19)): The cause has not yet been identified.
- **Shadows**, particularly on AMD GPUs ([#16](https://github.com/defaultdotcfg/rushlauncher/issues/16)): Still under investigation.
- **Freezing during loading on some PCs** ([#21](https://github.com/defaultdotcfg/rushlauncher/issues/21)): No fix yet.
- Controller trigger vibration remains disabled.

Thanks to everyone who tested and submitted reports.

## v0.4.1 — AMD GPU fixes, playlist volume and Spotify

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

**On the first launch after updating, shaders are compiled again.** This takes a few minutes. Let the process finish without skipping it.

### Fixes
- **AMD, flickering or corrupted-looking graphics** when the internal resolution is set to 1920x1080: Fixed.
- **AMD, GPU crashes during races** (the driver was restarting): Fixed.
- **Playlist album artwork** was appearing upside down in the "Now Playing" notification.
- The graphics diagnostics option now records more information when the GPU crashes, helping with reports.

### New Features
- **Playlist volume normalized to match the game's soundtrack:** Each of your songs is automatically lowered to match the volume of the original soundtrack. Audio files are not modified. MP3, M4A and FLAC files start at the correct volume immediately. With OGG and Opus, the volume is adjusted while the music plays the first time. The adjustment only lowers volume: songs that are already quieter than the original soundtrack remain unchanged.
- **Spotify instead of the in-game music (experimental):** In the **Playlist** tab, enable **Use Spotify**. Open the Spotify app on this PC and choose what you want to listen to. The game controls playback, pauses and skips tracks (**L3** or **F8**) and displays the album artwork notification. No login is required in the launcher; it uses Windows media controls.
  - Keep Spotify's volume at 100% and enable "Normalize Volume." The game lowers Spotify's volume through the Windows mixer and restores it when paused or closed.
  - Audio must be playing on this PC. If you're using another device through Spotify Connect, the game can control tracks but cannot adjust the volume.
  - If the game crashes, Spotify's volume may remain low in the mixer. Reopen the game or adjust it manually in the Windows mixer.

### Thanks
- Thanks to **Daemon**, **fabioap-cpu** and **Radec** for testing on AMD GPUs and providing logs that helped identify the major issues.

### Known Issues
- **AMD GPUs:** The fixes have been confirmed by one tester. Shadow issues ([issue #16](https://github.com/defaultdotcfg/rushlauncher/issues/16)) are still under investigation. If you still experience flickering or crashes, open an [issue](https://github.com/defaultdotcfg/rushlauncher/issues) and attach the report from **View Log > Generate Report**.
- The game may still freeze on first launch on some PCs ([issue #17](https://github.com/defaultdotcfg/rushlauncher/issues/17)).
- Trigger vibration (DualSense and Xbox) remains disabled.

## v0.4.0 — In-game notifications, achievements, DualSense and playing with friends

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **In-game rendered cards (new):** Achievement and music cards are now rendered directly into the game's image before it reaches the screen, instead of appearing in a separate overlay window. They work in every display mode (windowed, borderless and fullscreen), are included in screenshots and recordings, and do not interfere with other applications. Set `[Overlay] InGame=0` to return to window-based overlays. Default position: bottom-left corner, just above the menu buttons (`[Overlay] Corner` changes this).
- **In-game achievement notifications (new):** Whenever the game unlocks an achievement, a notification card appears in the corner of the screen with its icon, name and description (using the Windows language when the game has that translation). Each achievement is only displayed once (`ach_seen.txt`, stored next to the game, tracks previously displayed achievements).
- **Original soundtrack information in the "Now Playing" card (new):** When using the game's music, the card displays the licensed song currently playing (artist and title). Set `[Overlay] GameMusic=0` to disable this.
- **"Now Playing" card (new):** When your playlist is active, each new song displays a notification in the corner with its artwork, title, artist and album (read from the file's metadata tags). Press **L3** (left stick click) or **F8** on the keyboard to skip to the next song. The card displays the "L3 / F8 • Next" hint in the bottom-right corner. Options in `onrush.ini`: `[Overlay] Enabled`, `Corner` (TopRight, TopLeft, BottomRight, BottomLeft), `Scale`, `Seconds`; `[Music] SkipWithL3=0` disables L3.
- **Play with friends (new):** The launcher's **Online** tab lets you create a lobby or join a friend's lobby from one PC to another. Once everyone is in the lobby, the host starts a race in **Custom Game**, and everyone else joins automatically.
- The tab displays open lobbies on your local network and the address to share with friends. Players joining during an ongoing race will enter once it ends.
- **DualSense (PS5) directly over USB:** The game detects the controller without requiring Steam Input or DS4Windows. If the controller is already detected as an Xbox controller (XInput), it continues to work that way.
- **Controller vibration:** DualSense and Xbox controllers use standard motor vibration, as before. Trigger vibration is not included in this release (the option was hidden from the **Controls** tab) and will return in a future release with further improvements.
- **Offline progression and unlocks (Profiles):** When **Offline Progression** is enabled for a profile, the launcher automatically disables **Unlock All** and **Unlock Cosmetics** (offline progression replaces both). **Console-exclusive liveries** (Xbox and PlayStation) are always unlocked, and the option has been removed from the launcher. **This does not affect saves from previous versions:** The launcher does not modify existing saves, and offline progression is stored in a separate file (`gslocal_state.txt`) inside each profile's folder. If you want to keep your old save untouched, you can use a new profile for offline progression.
- **Automatic controller button icons during gameplay:** With Automatic selected, icons switch between Xbox and PlayStation depending on the controller being used (including when switching controllers while the game is running). Fixed icon selection is still available.
- New **Controller Input** option in the Controls tab (Automatic, XInput only or Direct HID only).

### Fixes
- **Pipeline cache:** On AMD GPUs, the game now keeps its own pipeline library and recovers from slow loading.
- **White screen when launching the game:** The window now only appears once the first frame is ready (previously, it remained white for several seconds during loading).

### Thanks
- Thanks to **fabioap-cpu** for contributing a Radeon RX 6800 XT report (issue #14), which helps investigate AMD GPU graphics issues.

### Known Issues
- **AMD GPUs:** Some AMD GPUs may still experience screen flickering, corrupted graphics or white screens during races, regardless of driver version. Investigation is ongoing.
  - **AMD GPU users: Please keep sending logs!** For every new release, open an [issue](https://github.com/defaultdotcfg/rushlauncher/issues) with the report generated through **View Log > Generate Report** (logs, settings and F11 captures). Every AMD log helps us identify the cause.
- Trigger vibration (DualSense and Xbox) is disabled and hidden. It will be improved in a future release.

## v0.3.3 — Console-exclusive liveries, PlayStation icons and fixes

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **Base game and update detection:** Below the tabs, the launcher now displays whether the base game and final update were found (green when detected, red when missing), along with each version number. The log and report include the same information.
- **Console graphics quality:** New **PS4**, **Xbox One X** and **PS4 Pro** options, using the graphics settings from each console version.
- **PlayStation button icons:** When a PlayStation controller is connected, the game displays ✕ ○ □ △ instead of Xbox buttons. This can be configured in the launcher's **Controls** tab (Automatic, Xbox or PlayStation).
- **Console-exclusive liveries:** A new option in the **Profiles** tab unlocks the 8 Blue PS4 liveries and the 8 Green Xbox liveries in the garage.

### Fixes
- When the launcher is installed in a different folder from the game (for example, when a new ZIP is extracted next to the old one), it now updates the port files in the game folder before launching.
- Fixed the game crashing during the first few minutes on AMD GPUs. This fix was made with help from Daemon, from the Project Rusher team.
- When the game is installed on drives D:, S: or T:, saves, screenshots and records are now written correctly (fixing the save error).
- The launcher now accepts game copies that do not yet have the final update installed and offers to apply the update, instead of incorrectly reporting that the folder does not contain ONRUSH.
- Fixed the game crashing when entering Photo Mode or changing graphics quality.
- On laptops with two GPUs, the game now uses the dedicated GPU (fixing the white screen).

### Thanks
- Thanks to the **Project Rusher** team: **Daemon**, **Nanza** and **MakaMi3rda**, for their help with this release. Special thanks to Daemon for the testing that led to the AMD crash fix.

### Known Issues
- Some AMD GPUs may still display white screens during races. Investigation is ongoing.

## v0.3.2 — More complete graphics diagnostics

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **Graphics Diagnostics** now also records ambient light and exposure values for each measured frame in the log, helping identify the cause of white screens on some AMD GPUs.

## v0.3.1 — Graphics diagnostics and bug reports

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **Generate Report** button on the log screen: Combines logs, settings and the latest screenshots (F11) into a single ZIP file that can be submitted with a bug report.
- **Graphics Diagnostics** option in advanced settings: Measures the image during races and records which rendering stage a visual issue occurs in (for example, a white screen or black spots). This helps identify issues that only happen on certain GPUs.

### Fixes
- The game can now be captured with RenderDoc (a graphics debugging tool). Previously, it crashed immediately upon launch. The launcher now removes an unused console file from the game folder that was causing the issue.

## v0.3.0 — In-game playlists, DLSS and FSR 3.1/4, switch user

**How to update:** The launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### New Features
- **Settings > Switch User** now works: Displays the launcher's profiles, and the game restarts using the selected profile and its unlocks. An in-game notification confirms the switch.
- **Upscaler** now includes two new options: **NVIDIA DLSS** (RTX GPUs) and **AMD FSR**, now using FSR 3.1 (or FSR 4 on supported AMD GPUs). Both make the image significantly sharper when the internal resolution is below 100%. If the GPU does not support DLSS, the menu displays a warning and the game uses FSR instead.
- **Custom Playlist:** Your own music, configured in the launcher's Playlist tab, plays instead of the game's soundtrack. Playback follows the game's state: music pauses during loading and when paused, and uses the game's music volume.
- New **Settings > Playlist** page, also available in the pause menu settings. Choose between the game's music and your playlist, play tracks in order or shuffle, and enable or disable individual songs. The launcher saves these preferences.

### Fixes
- The game no longer crashes when reaching the main menu on PCs running applications that draw overlays over the game.

## v0.2.0 — In-game graphics settings, FSR 2, mouse support and clouds

**How to update:** There is no need to delete the launcher folder. Starting with v0.1.1, the launcher handles updates automatically. You can also extract this ZIP over your existing installation folder. The first time you click PLAY after updating, the launcher rebuilds some previously compiled shaders.

### New Features
- New options in **Settings > Graphics**, directly inside the game:
  - **Graphics Quality:** From Ultra Low to Ultra, or Console (the original visual settings).
  - **Frame Rate Limit:** From 30 to 240 FPS, or Unlimited.
  - **V-Sync:** On or off.
  - **Detailed Settings:** Internal resolution (50% to 200%), shadows, environment detail, vehicle detail, tessellation, fog, lighting effects and debris. Selecting a graphics quality preset changes all these values to match that preset, after which each setting can be adjusted individually. Some settings only take effect starting with the next race.
  - **Display Mode, Aspect Ratio and Resolution:** Display mode (borderless, windowed or fullscreen) changes immediately. Resolution, now with proper 16:10, 21:9 and 32:9 options, takes effect the next time the game launches.
  - The same options are also available under **Settings** in the pause menu, replacing "Visual Elements," and can be changed during a race.
- Settings are saved for the next session, and the launcher's V-Sync option now works.
- Two new race camera views: **Hood** and **Cockpit** (first-person). The camera switch button (RB or E on the keyboard) now cycles through Far, Near, Hood and Cockpit. Your last selected camera is saved.
- New **Settings > Voice and Text** page: The text language changes immediately without restarting. The voice language can also be selected here and takes effect the next time the game launches (an in-game notification reminds you of this when changing it).
- New **Upscaler** option under Settings > Graphics: **TAA** (the game's original option) or **FSR 2** (AMD), which sharpens the image when the internal resolution is below 100%. Works on any GPU and can be switched immediately.
- During races, the **mouse rotates the camera** (like the right stick). After leaving the mouse idle for a moment, the camera returns behind the car. You can disable this or adjust its sensitivity in `onrush.ini` ([Controls] MouseLook / MouseSensitivity).
- **Mouse support in menus:** Hovering over an option selects it, left-click confirms, right-click goes back, and the scroll wheel moves up and down. For options with arrows, clicking ‹ or › changes the value. This also works in the pause menu and vehicle selection.
- New **Quit** option in the game's main menu: Closes the game and returns to the desktop after confirmation.
- The game launches much faster: The startup screen no longer waits for online servers, which are no longer available, and goes directly into offline mode.
- Discord now displays "RushLauncher" and the version currently in use.
- **Redesigned launcher:** Cleaner graphite colors in both dark and light themes, with a simple background using the launcher's colors. The profile list also follows the selected theme.
- The game's graphics options are also available in the launcher under **Settings > Graphics**. Changes made in either location are reflected in the other.
- **Minimize launcher when playing** is now enabled by default.
- The launcher executable is now named **RushLauncher.exe**. If you update through the launcher, no action is required: the old file is automatically replaced.

### Fixes
- Switching graphics quality from Console to Ultra while the game is running no longer crashes the game.
- Alt+Enter now correctly switches between fullscreen and windowed mode.
- The launcher log no longer overlaps the sidebar.
- The selected resolution is now the game's actual resolution (previously, the image was always rendered at 1920×1080 and stretched). Ultrawide displays now show the entire race at the correct width, without distortion.
- The launcher now includes an **Aspect Ratio** option, and the resolution list adjusts to the selected aspect ratio.
- Lighting is now more accurate to the Xbox version: Sky haze once again contributes to ambient lighting, and several sky, fog and screen effects that previously appeared washed out are now visible.
- Clouds have returned to the sky, and the horizon now has the Xbox version's light haze.

## v0.1.5 — Windows 10 crash fix

**How to update:** There is no need to delete the launcher folder. Starting with v0.1.1, the launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### Port
- The game crashed on the very first frame on Windows versions different from the one used during development (for example, Windows 10 22H2), with a crash in `dxgi.dll`. An old bridge diagnostic used to overwrite 14 bytes of `dxgi.dll` at a fixed address, which was only valid for a specific Windows build. This hook has been removed.

### Translator
- The game packages also contain approximately 5,600 shader containers without Xbox programs, which the game never uses. The log previously reported them as Python errors (`AttributeError: 'NoneType' object has no attribute 'find'`), making them look like shader preparation failures. They are now reported as "no Xbox program (not used by the game)".

## v0.1.4 — Game folder now reconnects to moved or renamed copies

**How to update:** There is no need to delete the launcher folder. Starting with v0.1.1, the launcher handles updates automatically. You can also extract this ZIP over your existing installation folder.

### Launcher
- If the ONRUSH copy used during preparation was moved, renamed or deleted, the `dat` and `EmbeddedXvd` shortcuts in the game folder would point to nowhere, causing the game to crash immediately on launch. Now, when you click PLAY, the launcher detects this, shows where the previous copy was located, asks you to select the new folder (applying the patch if it is not version 1.80), and reconnects the game folder to it. Log diagnostics now verify the actual packages (`dat\index\dat.ndx`) instead of only checking whether the shortcut exists.

## v0.1.3 — Fixes for updating the game to version 1.80

**How to update:** There is no need to delete the launcher folder. On v0.1.1 or v0.1.2, the launcher handles updates automatically. You can also extract this ZIP over your existing installation folder. Deleting the folder would remove the already prepared game, shaders and settings.

### Launcher
- Preparing the game again after applying the patch could fail with "copy SplashScreen.png (error 32)": The launcher kept the background image open while displaying it on screen. The image is now loaded into memory, leaving the file free for other operations.
- `onrush-pc.exe` is now recreated whenever `game_release_xbox.exe` is newer. Previously, if preparation stopped halfway through after applying the patch, `onrush-pc.exe` could remain an outdated version of the game and crash on launch.

## v0.1.2 — v0.1.1 hotfix

**How to update:** There is no need to delete the launcher folder. On v0.1.1, the launcher handles updates automatically. You can also extract this ZIP over your existing installation folder. Deleting the folder would remove the already prepared game, shaders and settings.

### Launcher
- PLAY now checks the game version before launching. A folder prepared using version 1.0.64980.34 (for example, an installation carried over from v0.1.0 and reused in v0.1.1) would cause the game to crash immediately. The launcher now locates the original copy through the `dat` shortcut, asks for the update patch folder, updates the copy to version 1.80.100.100 and prepares the game folder again. If the original copy cannot be found, the launcher asks you to select it ([#2](https://github.com/defaultdotcfg/rushlauncher/issues/2)).

## v0.1.1 — Final game version, profiles, screenshots and graphics fixes

**Important:** Starting with this release, the port only targets the final game version, **1.80.100.100**. If your copy is version 1.0.64980.34, the launcher will ask for the update patch folder and automatically apply the differences (patch files are moved into the game folder, not copied).

### Launcher
- The project is now called **rushlauncher**: The window and messages use the new name, and update checks now point to the `defaultdotcfg/rushlauncher` repository.
- New icon for the launcher and `onrush-pc.exe` (existing installations will recreate `onrush-pc.exe` with the new icon the next time PLAY is clicked).
- Larger logo, centered in the sidebar across all tabs (Playlist and Photos previously displayed only text or nothing).
- **Profiles tab:** Create, rename, delete (moves to the Recycle Bin) and select saved profiles. The profile name is used as the player's name. Two per-profile switches, applied at runtime only (the save is not modified):
  - **Unlock Cosmetics:** Unlocks online-mode outfits, tricks, tombstones, celebrations, vehicles and crashtags.
  - **Unlock Everything (Cosmetics and Events):** Also unlocks career events.
- **Controls tab:** Remap keyboard keys that act as Xbox controller buttons. Two keys can be assigned per action (accelerate, brake, steering, D-pad, A/B/X/Y buttons, LB/RB, View, Menu, L3/R3 and right stick), with options to clear bindings and restore defaults. The mapping is saved in `onrush.ini` and takes effect the next time PLAY is clicked. Opposite keys pressed simultaneously (for example, left and right) cancel each other out instead of prioritizing the last key pressed.
- The keyboard D-pad now has dedicated keys (1, 2, 3 and 4). Previously, W, S, A, D and the arrow keys also triggered the D-pad, meaning that accelerating with W could open the taunt list during a race.
- **Light and Dark Themes:** Choose between them under Settings → Launcher Theme. The change applies immediately and also affects the shader preparation window.
- **Discord Rich Presence:** The launcher previously only attempted to connect at the exact moment the game launched. It now retries every 15 seconds while the game is running, so it works even if Discord is opened after the game or restarted while playing. If Discord rejects the connection or activity, the reason is recorded in the launcher log.
- **Minimize Launcher When Playing** (Settings): The launcher minimizes when the game starts and reappears when the game closes.
- **Photos tab:** Gallery of screenshots taken in-game (F12), with multi-selection, Select/Deselect All, opening photos, deleting selected photos (Recycle Bin) and opening the screenshot folder.
- The Play tab displays the active profile and its playtime, and lets you select the game folder and patch folder (the Installation tab has been removed).
- The option to launch directly into gameplay has been removed.
- New appearance: The **Rush Launcher** logo replaces the sidebar text and is now used as the window and executable icon.
- The Playlist tab is temporarily hidden until the feature is better integrated into the game.
- **One-step shader preparation, without launching the game:** The launcher reads shaders directly from the game packages (`dat\`) instead of launching the game multiple times to collect them. Translation and compilation happen in a single parallel pass with one progress bar. All shaders are now compiled using DXC (FXC could take up to 1 minute on some compute shaders), so the "optimize when the game closes" step is no longer needed.
- Faster translator with exactly the same byte-for-byte output: DXC now runs inside the process (previously, a separate `dxc.exe` was launched for every shader), with up to 16 parallel processes and cached reads and patterns in the translator. The approximately 13,000 shaders in the final game version now take about 3 minutes instead of 256 seconds (16 threads).

### Game
- Port updated to version 1.80.100.100.
- Fixed the game crashing during the intro video when "Skip Intro" is disabled.
- Game launch arguments are now correctly passed to the game (the bridge previously passed empty arguments).
- Pressing Alt or F10 by itself no longer freezes the game (it previously opened the window menu, freezing the image until Esc was pressed).

### Graphics
- Characters and drivers are visible again (cockpit, menus and garage).
- Crystal-skinned faces and trees appearing as gray cards: A common cause was found in the translator (a constant read was using an address that had already been overwritten). Translator revision 4: The launcher automatically retranslates shaders when updating to a new revision.
- Fixed black trees (tree pass depth handling).
- The "Choose a Vehicle" and "Game Paused" screens once again display the blurred game background instead of remaining black. Translator revision 6.
- Sun lens flare no longer passes through walls or terrain. Translator revision 5.
- **Sun Shadows:** The cascade shadow mask pass was being translated with per-lane divergence instead of 64-lane wave divergence. As a result, distant terrain was completely shadowed, and the ground in the pre-race menu appeared white. The entire map now receives sunlight correctly, and tree and vehicle shadows are visible. The race's main lighting compute shader uses the same handling (environment and sand colors are now much closer to the Xbox version). Translator revision 9.
- **Fog and Atmosphere:** The volumetric fog pass (froxels) also used per-lane divergence. With this fixed, fog and atmospheric haze return: the pre-race menu now has foggy mountains, light blue ground and a bright sky, while races have much more natural sand and ocean colors.
- **GPU Particles Enabled:** All 22 previously disabled emitter kernels now run again (indirect dispatch safeguards prevent the previous crash). Effects such as blue electric glow/aura, debris and splashes are now visible. Translator revision 8: The launcher automatically clears the old `skip.txt` file.
- **Rush Aura in Team Colors:** The aura and car respawn effects previously appeared orange for everyone. The translator was merging `t35` (SRV) and `u35` (UAV) declarations into one. The competitor table (672-byte records) was being treated as a raw buffer read with a 4-to-12-byte stride, and emitters were reading team, vehicle class and position data from incorrect locations. The aura now appears blue for the blue team and uses the correct colors for each vehicle class. Translator revision 11.
- **Cyan Trails and Ghosting:** Moving cars, dust and tree edges were leaving cyan/red trails. The temporal upscaler was reading an incorrect red value from shared memory (a `ds_read2_b32` address register that was also the first destination was overwritten before the second half of the read). This has been fixed. Translator revision 12.
- **Cardboard Trees:** Dark, translucent panels were appearing around trees (the entire foliage cards). The tree G-buffer pass does not use an alpha test and relies on an EQUAL depth test against the pre-pass to cut out leaves. An old bridge workaround (from the black tree fix) changed EQUAL to GREATER_EQUAL, causing the entire card to be rendered. With pre-pass and G-buffer positions now identical, the original EQUAL test is restored.
- **GCN-accurate Waterfall Loops:** The `scc` operation for 64-bit masks and loop exits using `vcc`/`exec` were calculated per lane. In loops selecting bindless textures for each particle, each lane exited as soon as its texture was read, leaving subsequent samples without neighboring quad lanes (undefined derivatives and mip levels). The entire wave now remains in the loop while any lane is still active, matching Xbox behavior. Translator revision 13.
- **Missing Water and Dust Sprays:** When driving through the river, spray was barely visible (translucent, dark and bluish), and dust raised by cars on sand disappeared. The particle lighting compute shader was reading the sun cascade shadow matrices from incorrect registers: indexed constant buffer reads with 1 to 3 components (`tbuffer_load_format_x/xy/xyz idxen`) used the format size (4/8/12 bytes) as the index stride, but constant buffers use float4 registers with a 16-byte stride. Every particle inside the cascades was therefore fully shadowed. Spray now appears white and opaque, just like on Xbox, and dust and splashes from other cars are visible again. The same issue existed in approximately 1,200 other shaders.
  Translator revision 14.
- Sky capture shaders with structured divergence (translator revision 7). The launcher automatically retranslates shaders when a new revision is installed.
- 12 of the 13 shaders previously rejected by the translator are now translated. Drawing calls involving shaders that are still unsupported are ignored instead of producing corrupted graphics.

## v0.1.0 — First Public Release

First public release of the native **ONRUSH (Xbox One 1.0.64980.34)** PC port for Windows x64 using Direct3D 12. No game files are included: you must own your own copy of the game package (see the README).

### What Works
- The game launches and runs natively on PC: title screen, EULA, menus, tutorial and races (tested in Countdown on Big Dune Beach), with XInput controller support.
- Real-time translation of console shaders (GCN → HLSL), generated on your machine from your own copy of the game.
- On-disk pipeline cache: After the first run, tracks load without recompiling shaders.

### Graphics
- Full G-buffer lighting: sunlight, surface normals and relief, and vehicle paint.
- Ambient lighting and reflections (environment and irradiance cubemaps).
- Precomputed sky and atmosphere: gradient sky, bright sand, blue water and blue-tinted shadows instead of black ones.
- Distant trees and terrain are visible again (tessellation bypass), with no holes appearing on the horizon when jumping over ramps.
- UI: Blurred EULA background, gradients, selection bar and VHS effect on the crash camera.
- "PREPARE / COUNTDOWN" intro screen with the vehicle rendered correctly.
- Fixed black strips on the ground, the moving grid of colored blocks and the green "ghost" effect on rocks.

### Audio
- Game audio (sound effects, music and voices) through WASAPI.
- **Custom Playlist:** Play your own music during the game (the original soundtrack is muted), with shuffle and volume control.

### Launcher
- **Automatic game setup:** When clicking PLAY (or selecting the game folder), simply point the launcher to your own game copy, meaning the extracted package containing `Mount` and `EmbeddedXvd`. The launcher:
  - Copies the executable and small files (~60 MB) into its own folder.
  - Links `dat` and `EmbeddedXvd` as shortcuts to your game copy.
  - Creates `onrush-pc.exe` (the game appears as ONRUSH™ in Task Manager).

  Your original game copy is not modified. This can also be done through the command line: `-setup "<path to game copy>"`.
- **Automatic shader translation**, with no Python or Windows SDK required: The translator is included (`translator\`).
  - On the first run, PLAY launches the game several times in a small, muted window so it can record the shaders it uses. The launcher translates everything and only then launches the actual game.
  - New shaders (tracks and menus you haven't visited yet) are translated when the game closes or the next time you click PLAY.
  - Approximately 120 compute shaders take between 3 seconds and 1 minute each to compile. They are compiled in fast mode first, reducing initial preparation from more than 10 minutes to just a few minutes. The optimized versions are compiled when the game closes, and this step can be skipped and resumed during the next session.
  - Uses a maximum of 8 compilation processes, limited by available memory.
- Resolution, display mode (borderless, windowed or fullscreen) and VSync.
- Launcher available in Portuguese, English or Spanish; game text and voice languages can be selected separately.
- **Skip Intro** option (legal screen and logos): Reach the title screen in approximately 2 seconds.
- Player name with its own save and configurable save folder.
- Photo Mode: **F12** saves an image without the HUD in PNG or JPG format.
- Discord Rich Presence.
- **Playlist** tab: Create, rename and delete playlists; drag and drop songs and folders; reorder tracks; search; and listen to previews.
- **Preparing Shaders** screen when clicking PLAY, with a progress bar and skip button: translation, compilation and pipeline caching.
- Built-in log viewer (view, copy and clear), and the game launches without a console window.
- Concise logs: Each repeated message type is only displayed a few times, and each log stores only the current and previous session (`*.prev.log`).
- **Debug Mode** (Advanced Options), disabled by default: Full bridge logging and periodic `frame_*.bmp` screen captures.
- Alt+F4 and the window's close button both close the game.
- **Automatic Updates:** The launcher notifies you when a new version is available on GitHub. If you accept, it downloads the ZIP, verifies its SHA-256 checksum, closes, updates its own folder and launches again. Settings, saves and shaders are preserved.

### Stability
- Fixed GPU crashes caused by invalid indirect dispatches and draws (particles).
- Fixed crashes when pressing A during the intro, failures when loading the tutorial, and crashes during loading and vehicle selection.

### Known Issues
- Smoke appears as rectangles with black backgrounds, and black patches appear on the ground (including in the Rush trail).
- Pixelated blocks appear on trees, water and rocks, and water may have rainbow-colored reflections in some areas.
- Characters are invisible on the customization screen (only hair and outlines are visible).
- Green Countdown gates are invisible (only the arrows appear).
- Clouds, lens dust and vehicle water splashes are still missing.
- Occasional crashes after a race ends.
- Online mode, multiplayer and server-dependent cosmetics are unavailable.
- New tracks may appear with missing objects until the game is closed and their shaders are translated.