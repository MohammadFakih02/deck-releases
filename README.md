<div align="center">

<img src="docs/icon.png" width="96" alt="Deck icon">

# Deck

**One tray app for your Windows gaming PC.** A launcher, a live dashboard, PowerToys-style tools, full CPU / GPU / fan control, an in-game overlay, Windows tweaks with an exact undo, and a phone remote that can also be your PC's speaker and microphone. It replaces MSI Afterburner, your motherboard's fan software and the usual debloat scripts.

[![Release](https://img.shields.io/github/v/release/MohammadFakih02/deck-releases?label=download&color=4f8cff)](https://github.com/MohammadFakih02/deck-releases/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<img src="docs/screenshots/home.png" width="860" alt="Deck's Home page: the game you're playing on top, then clock, PC readings, performance profiles, sound mixer and quick actions">

</div>

## Download

Get the setup (**`Deck_<version>_x64-setup.exe`**) from the [latest release](https://github.com/MohammadFakih02/deck-releases/releases/latest) and run it. Deck lives in the tray; open it by resting the mouse in the top-left corner of the screen, or by clicking the tray icon. What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

> The setup isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info → Run anyway**.

The setup asks for admin rights once and installs Deck to `C:\Program Files\Deck` (an older per-user copy is removed; your settings stay). It also sets up Deck's admin start, so there is no "Set up" to press afterwards, and Deck starts hidden in the tray. From then on Deck updates itself from GitHub releases (when no game is in front; Settings → About). With **Restart after a crash** enabled, Deck can request a background restart after an unexpected exit or graphics driver update. Check the tray to confirm it reopened. After three recorded unexpected exits in ten minutes, restart requests stop. Reopening within 30 minutes normally pauses hardware tuning for review. Check the log for individual recovery results.

For local development, setup checks the selected build before replacing Deck.exe. If setup reports a background start failure, open Deck from the Start menu and check the tray.

Hardware control (fans, lighting, CPU power limits, GPU tuning), most Windows tweaks, and the CPU's clock, power and temperature readings need administrator rights. Open any hardware page and click **Restart as administrator**, or **Admin** on Home's CPU card: one admin prompt, and from then on Deck starts with those rights through scheduled tasks, so it never asks again. Programs Deck opens for you still start as your normal account. How Deck keeps those admin rights from being borrowed and how to report a security problem are in [SECURITY.md](SECURITY.md).

**Needs:** Windows 10 or 11 (64-bit). Optional: [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) for the in-game overlay (Deck can install it), an NVIDIA card for GPU tuning, [VB-CABLE](https://vb-audio.com/Cable/) (free) for the phone as a microphone (Deck fetches VB-Audio's own setup for you).

## What's inside

**Devices on this network** in PC to PC finds nearby devices while its card is open. Names stay local; discovery pauses during games and stays off on Public networks.

Drive health shows SMART changes over up to 90 days, with optional NVMe warning levels and drive notifications. These are early warnings, not a clean bill of health.

Diagnostics › **Crashes** shows a 30-day Windows crash timeline with kind filters, readable dump summaries and a private-data-scrubbed report, the profiles that were on during crashes, and Deck's own health. Reads pause during games; unavailable sources say so. Records and module hints do not prove a cause.

Open **Deck health** to see which background tasks stopped or are retrying. **Check again** refreshes the report. If saving settings is unavailable, restart Deck before changing preferences. A failure in PC transfers no longer prevents project sync from starting.

If **Crash recovery** or **Hardware recovery requests** are unavailable, check your fan and GPU settings before resuming tuning. A restart request alone cannot confirm that the hardware was released.

If Deck health reports a scheduled task problem, check that Task Scheduler can read Deck’s tasks. If setup cannot confirm **Start with Windows**, check your settings and backups before running setup again.

In **Settings → General**, **Start with Windows** opens Deck in the tray at sign-in. Without administrator access, your choice applies on the next administrator start. If Windows refuses it, check Task Scheduler permissions and restart Deck as administrator to retry.

Opening Deck again brings back the existing window. If Deck is still starting, give it time to finish before retrying a shortcut.

Use **Settings → About → Check for updates** to retry a failed check. Deck checks GitHub for the selected channel. If an earlier offer has changed, review the new version before installing.

**Stop the download** pauses automatic retry for a day. You can retry manually. If Deck cannot keep the delay after restart, it warns you. A failed pre-update backup appears in About and the update continues. **Go back** requires a backup and a checked copy of the previous installer. Deck skips automatic installation of the version you left.

The sidebar starts with Home, Gaming, Audio and Devices & lights. Under Computer, find Hardware, Storage, Apps and Power & time. Under Tools, find Windows, Desktop tools and Connections. Settings stays at the bottom. Project sync stays hidden unless it is on or you choose to show it. You can reorder sections and tabs.

Use **Sensors → Overview** for CPU and GPU readings. **Graphs → My layout** returns to the custom panel grid. On **Soundboard**, choose **Play with keys** to trigger pads 1–9 while the board has focus. Esc exits. Tab moves from Stop all to sound search. In Performance overlay, Undo restores the previous preset only while the readings and style still match what you applied. In **Windows tweaks**, the Preview selector changes only the example. Use the setting itself to make a change.

PC to PC includes a read-only **Wake readiness** card for this PC, with Windows wake details, Fast Startup and the addresses a sender needs. It checks when the page opens and does not change settings.

### Everyday

| | |
|---|---|
| **Home** | Choose Everyday, Gaming or Hardware at the top of Home. Each has its own arrangement and spacing. Use Edit Home → More to switch automatically while playing. Everyday shows the game you're playing or played last on top, with its artwork, time played, sessions and profile chips, +1/Undo for games with a death counter, and a **Not a game** button if Deck picks up the wrong program. Then clock and calendar, now playing, PC cards (usage, clock, power and temperature for CPU, GPU, memory, VRAM or network; pick them with the tile's settings icon), one-click CPU/GPU profiles, sound mixer, pinned and frequent apps, quick actions, clipboard, timers, network, cooling, lighting, energy use and battery levels. Drag tiles anywhere, resize them, hide them and bring them back. |
| **Search** | Start-menu and Store apps, files (Deck's own index), every Deck page, setting and tweak, a calculator, unit / currency / number-base conversion, games, clipboard and the web. Understands `timer 10m`, `sleep in 30m`, `awake 2h`, `kill discord`. |
| **Device batteries** | One shared battery tray icon, a native battery pop-up, an optional taskbar widget and low-battery warnings for controllers, Bluetooth headsets, mice and keyboards, each with its own name, level and options on its card (Devices › Device batteries), compact icon styles, and a device report you can copy. |
| **Clipboard** | Text, Images and Files tabs, pins, search across a tab or all history, a selected-item inspector and "paste as"; skips password managers. History, image, paste and retention settings sit under the history on the same page. |
| **Music & volume pop-ups** | Optional cards that never take the focus: music (name first, cover later; controls and seek), volume, microphone, sound device, lock keys, brightness, airplane mode and charger. Volume can pair with music or share its card. Choose skips, song endings or both, with advanced end tolerance and per-app music rules. Show the current song from the tray. Each kind has its own switch and duration; all off by default. Native, noninteractive cards over games. |
| **Mixer** (the old Sound & mic) | Default output, master and per-app volume, media sessions; on Devices every microphone with boost, mute, which mic apps and calls use, and Listen to this device; rename devices. |
| **Mic and Soundboard** (the old Voice & soundboard) | One Mic page: what others hear right now with one Processing switch (off passes your plain mic through), your mic with level, input volume and a 5-second test, a setup check with one-click fixes, the stages acting on your voice now, and voice effects; soundboard clips through VB-CABLE, with tray and phone controls, an optional default-mic switch that puts the old mic back, and MicDrop settings import. |
| **Power & time** | **Keep awake** (type 1 to 43,200 whole minutes to start or replace a session. Use **+30 min** to add time to its existing end. For downloads, choose the incoming speed and quiet time. Deck waits for activity first. Streaming can count. For an app, choose its executable. **Refresh apps** updates the list. Deck waits up to 10 minutes to detect it and ends the request once all matching instances close. Choose **Indefinitely** for a manual session. **Keep screen on** can be set before starting. **Stop** ends this session. Use **Windows requests** → **Refresh list** to check what else may be keeping the PC awake. Other apps can still prevent sleep. Also includes Windows sleep times, "until downloads finish", and battery capacity trends and sleep drain on PCs with a battery), **Timers & breaks** (timer creation above paired stopwatch and break reminders), **Shut down when…** a time comes, an app closes, downloads finish (browser, Steam or any download), the CPU, graphics card or disk goes idle, the network goes quiet, media stops or you're away, optionally followed by "then when the PC is idle", with a warning you can cancel. Every threshold, the warning, keeping the PC awake while waiting, waiting while you play and closing apps that hold it up are your choice. Shut down, restart, sleep, hibernate and sign out ask for confirmation first; plans ask when you start them, showing the action and when it will run. A time missed while the PC slept is skipped, not run on wake. |
| **Your look** | 8 themes (including OLED and pure black), accent colours, frosted see-through opacity (separate for pinned), opening animations, and a low-spec mode for older PCs. Scrollbars, switches, tick boxes and sliders are drawn to match. A quick panel over a dimmed screen, a normal window, or pinned as a floating window over your other apps. |

### Gaming

| | |
|---|---|
| **Game profiles** | Use **Switch game** to search, filter or add games. Open **Default profile** for shared settings. A profile for each game, switched on when it starts and back when it closes: GPU mode or profile, CPU profile or the fastest power plan, a frame rate limit kept by the NVIDIA driver (or RivaTuner) with your monitors' own refresh rates to pick from, game priority, and what frees up the PC (close apps, quieter background apps, free memory, paused downloads). Finds Steam, Epic, Riot, EA, Battle.net, Ubisoft and GOG games with their artwork, and also recognises whatever Windows itself lists as a game, windowed or fullscreen, while leaving out launchers, crash reporters and installers. Organise the Games list with favourites, progress statuses and tags; filter them alongside search. Add a game by hand or mark a program as not a game. Keeps each session's FPS, watts and FPS per watt. Compare two sessions with recorded driver, game version, profile and RivaTuner frame-limit changes. |
| **Performance overlay** | Through RivaTuner (Deck can install it for you). A live preview stays beside the settings while you edit. Choose and group any reading, pick Afterburner-style looks and colours, and add a smooth frametime graph. Keys show the overlay, reset the figures and turn RivaTuner's framerate limiter on and off; the limit itself is set right there too. |
| **Controller overlay** | Your controller's buttons, sticks and triggers on screen over your games, drawn as a DualShock 4, a DualSense or an Xbox pad, matched to the one connected (or a compact strip, or keyboard & mouse keys). Five themes, three styles, PlayStation or Xbox labels, any size and corner, follows the game across monitors, fades when idle, stays out of recordings. Works with PlayStation, Xbox, GameSir and other controllers. |
| **Controller battery** | Controller readings in the shared battery tray icon and pop-up (green while charging, red when low), the same level on the overlay, and a warning at 15%. Reads GameSir dongles, PlayStation and Xbox controllers and Bluetooth pads, with no vendor software. |
| **Death counter** | Count your deaths in any game, per boss: attempts, wins, time and deaths before the first kill, play sessions, records and boss cards. Counts by itself in the games it knows, and in any other once you've counted a death there: from the death screen ("YOU DIED", "GAME OVER"…) or, for some games, the save file. It finds boss fights by itself, from the game's boss bar and name, including bosses it has never heard of. An optional 24 MB download reads more names and symbols like Sekiro's death screen. A death screen with no words can be taught once and shared so nobody else has to. An in-game counter (skull and number, a ring, or one huge number), a tray menu, keyboard shortcuts and a controller combo to count without leaving the game, Undo for every count, a share picture and CSV export. Works in any game, with extras for 17 hard ones; never reads game memory. |
| **Network** | Live rates with a 1-minute graph, click-to-copy IPs, speed test, ping, game-server ping for the game you pick, and a manual IPv4 path trace with saved hop results. |

### Hardware

On Fans, choose a channel or compare all fans. A signal is the controller’s requested output. A speed sensor measures RPM. Show channels at 0 RPM to see headers that may be empty or stopped. If channels change while you edit, reconnect the original controller or discard the pending changes.

Apply hardware changes saves pending changes across Fans, Lighting, the cooler display and hardware alerts together. If a save fails, retry or discard the draft. When another control changed the same setting, discard to load the latest settings before editing again.

When All fans shows Source missing, select Compare all fans and choose a replacement under Follow instead. Motherboard decides returns control to the board. A matching signal means the reported percentage agrees with the requested one. Check RPM separately to see how fast a fan is turning.
During a fan trial, Keep saves the fan settings you started the trial with. Later edits stay in the editor. If saving fails, retry while time remains or choose Restore. Reopen Fans to check the trial after reconnecting.
Game and time rules use saved fan presets. If a preset is unavailable, Time rules keeps its name visible. Choose Leave as is to remove that action. When the game closes, Deck keeps any fan modes you changed to a different preset while playing.
On Fans, open Curves to preview a temperature source without assigning it to a fan. The marker shows the target before safety limits or delays. Tab selects a point, arrows move it, Insert adds a point and Delete removes it. Escape cancels a drag.
Open Curve actions to copy or rename a curve. Keep both leaves the original available to game settings and time rules. Assigned fans and mixes use the new name. Review any affected rules when you save.
Delete this curve lists affected fans and rules. Choose another curve for those fans or let the motherboard take over. Restore default curves keeps independent copies of customized presets by default. Both actions stay in the draft until you apply or keep a trial.
In Calibrate & extras, choose the fan and two curves. Preview the highest, lowest or average speed before adding it to pending changes. On Curves, select a mix to edit it or confirm switching to a single curve.
For Follow another fan, pick the follower and the fan it tracks. Speed difference adds or subtracts percentage points. The preview estimates the target from the current reading. The controller can use its last requested speed instead.
Two speeds shows its settings directly under Mode. Enter whole percentages and leave at least 2°C between temperatures. In between, Deck keeps the previous speed or starts high. Correct any highlighted values or restore the previous pair before trying or saving changes.
Run preview tests a curve, mix or two-speed rule without controlling a fan. With quiet hours enabled, choose the simulated time. The simulation uses the same temperature for the CPU and the selected sensor and omits noise caps.
On Speeds, expand a fan’s ramp settings to set separate increase and decrease rates. Zero means immediate increases or the default decrease of four percentage points per update before quiet and noise limits. Clearing a field restores the previous rate.
On Curves, lower readings count after both the minimum drop and wait. Equal or higher readings restart the wait. The example shows the selected curve before fan limits.
Quiet hours use your PC’s local time. Matching start and end hours mean all day. The limit applies to curves, mixes and Two speeds until the temperature reaches the release threshold.
Stop case fans lists the channels Deck recognizes for this rule. Only case fans using a curve or mix qualify. The restart threshold is 3°C higher. Check the physical fans can restart.
Start again requests a restart for stopped hardware control. Check the current readings before relying on recovery.
Fan calibration keeps the last complete range if a reading is lost or the result cannot be saved.
Measure all stops at the first incomplete fan. In a noise test, choose Still quiet if you cannot hear the fan at full speed.
GPU profile drafts check the reported card and driver again before applying or saving. A saved profile can still fail to apply. Check the message before trying again.
Choose **Copy and edit** to tune a built-in CPU mode. Check sustained and burst limits separately. A dash means Deck could not verify the reading.
Use **Shortcuts and lighting** to change those options directly on a built-in CPU mode. During a trial, keep Restore available until Deck confirms it has ended.
Search Windows tweaks by setting or choice. If Deck cannot confirm a restore point, retry or explicitly skip it for this change.
In **Windows → Windows tweaks**, select a setting and use Compare to try a preview. Pin saves the setting to the Pinned filter on this device. Draft changes starts on. Choose an option, then select Apply. Turning drafts off lets you change individual settings immediately. Actions and advanced settings keep their own safeguards.
Under **Windows → Music & volume pop-ups → Music**, choose when to show a song. Select **One card** to include volume in the song card. New and Classic apply to all cards. Opacity affects the song card only.
In **Placement**, choose a position for all cards. Choose a card and move its width and height sliders, drag a handle or use the arrow keys. Hold Shift for 1% steps. **Reset size** affects just that card.
In **Desktop tools → Display**, choose a numbered screen. **Identify** shows the numbers on your monitors. **Refresh** checks for newly connected screens. Brightness limits must be at least 10 percentage points apart.
In **Arrange windows → Open windows**, choose a layout and check the preview. **Apply layout** moves windows. To move just one, select it and choose a numbered zone under **Snap layout**.
In **Desktop tools → Clipboard**, select an item to preview it. Turn on **Search all tabs** to include other types of items. Start a pattern search with `re:`.
Under **Connections → Network → Lag spikes**, pick a time to see the delay, affected parts of the connection and concurrent app activity. **Trace now** measures the current route. **Compare frame times** checks available game session data for a nearby hitch.
In **Tests**, choose **Lag while busy** and select two saved results to compare. Choose Speed test, Live ping or Trace the path to switch tools. In **Data per app**, search by name to inspect one app. **Clear all app totals** removes every app’s recorded totals across all time ranges.
In **PC to PC**, choose a recipient, check the files or text, then send. Use **Activity** to check completed transfers or **Share** to preview a link before creating it.
In **Phone → Connect**, choose **At home** or **Away from home**, then **Show pairing code**. Away pairing uses Tailscale.
Select a name in **Phone → Layouts** to preview the buttons. Choose **Edit buttons** to change them. The controller preview shows the positions shared across phones.
In **Project sync → Status**, choose what to sync. **Preview changes** shows what would change before you use **Sync now**.
In **Sessions**, use the arrow keys to switch between conversations. In **Projects**, select a folder to choose what syncs and which files stay local. **Log** searches recent activity, newest first.
In Settings → Features, search for a page or choose With hidden pages. If a group hides a page, enable its switch under Linked pages to restore your individual choices.
Hardware → Overview shows CPU and GPU readings. Pick a metric above either chart or open the list of apps using that device.

Project sync shows this PC’s version first and the other PC’s version second. In PC to PC, choose a recipient in Your PCs before sending.

In Settings → Appearance, choose Orbit and Iris for purple or Midnight for navy. Set pinned and regular opacity separately.

On desktop, a check inside the switch marks the on state. Open a dropdown to see the current choice marked with a check. Press Escape to close it without changing your choice.
If a cloud copy is missing part of a file, run Sync now on the PC that has the complete original.
Finish any open removal review before uninstalling several apps. If Deck cannot verify a removal, the queue stops.
If a watched folder cannot be read, Deck waits. If your display settings change during a preview, review the current mode before trying again.
If an app has just opened, wait for the next Processes refresh before ending it. Deck checks which process owns the ID again when you confirm.
If Deck cannot read a partial upload, check folder access on the PC and retry the transfer.
If the PC can’t send screen or controller updates, Deck ends the stalled connection and releases held controls.
If a game rule can’t read your settings, Deck retries while the rule remains active. Changing or disabling the rule cancels the old retry.
If Deck loses the current game’s frame data, its live numbers disappear until fresh readings arrive. A previous game’s FPS won’t carry over.
When you change an app’s output, Deck checks that Windows saved the choice for each session. If the app restarted during the change, refresh the mixer and check its output.
If screen sharing disconnects, its sound pauses until the screen reconnects. Phone as speaker works independently.
If an earlier microphone is disconnected, reconnect it and retry from Activity. Mixer Undo restores app, media and call outputs separately. If game mode reports pending power recovery, restart Deck to retry.
To wake an offline PC, connect to its local network and select **Wake**. If several adapters appear, choose the one on that network. A sent signal doesn’t confirm the PC started.
In PC to PC → Transfers, check the package IDs before installing received apps. If you cancel an installer, Deck stops the rest of the batch.
Changing PC sharing permissions or shared folders ends ongoing requests for shared files. Request the folder again after changing access. Files already delivered stay on the receiving PC.
If This PC can’t check hardware access, choose Try again. Copy specs uses the storage readings shown on the page. You can leave out free space, monitor names and the graphics driver version.
In Copy & verify, the bar shows bytes copied. Wait for Verified before relying on the copy. If Deck stops, keep the originals and inspect the partial copy.
Drive speed tests show how much data has been processed. Timed passes can finish before reaching the maximum. Cancel is available until Deck starts saving.
A sleeping drive or a missing temperature reading no longer resets a temperature warning while Deck runs.
Cancel applies to the network test you were viewing. A delayed click cannot interrupt a newer test.
Data per app counts traffic under Other when Deck cannot confirm which app was running. Those bytes still count toward your total.
In Connections → Network → Game servers, removing a custom entry keeps the other games pinned in their previous order.
In Connections → Network, choose Reveal public IP to check your address. Refresh after switching a VPN that routes only some apps or sites.
When you switch the overlay back to controller mode, Deck keeps your keyboard selections. Some Xbox controllers report a battery level such as low or full without a percentage.
If a selected section disappears, review the backup and choose again. If Deck warns that it could not put every file back, keep the before-restore copy and create a support report.
In Hardware → This PC, check GPU or CPU for the controls your hardware allows. Cached free space can differ from the latest sensor reading.
If two keyboards hold the same key, the overlay keeps it lit until both release it. Unplugging one keyboard clears its presses.
When you return to search, Deck waits for your selected result. If it disappears, choose another result with the arrow keys before pressing Enter.
If automatic paste is interrupted, check the destination before trying again. A snippet containing `{clipboard}` needs readable clipboard text.
If your game or death count changes while the tray menu is open, reopen it before choosing a boss or undoing a death.
When you hover over notifications, Deck keeps the latest alerts that fit and reserves room for a running countdown.
For skip-only music cards, Deck ignores stale timing. If your player crossfades early, increase Song end tolerance in Advanced. Pause and volume triggers work independently.
In Desktop tools → Arrange windows → Snap & rules, choose Customize to edit zones. Save a copy and select it in the layout gallery to start using it.
If a sound fails, repair the file and add it again from the same location. Deck keeps the existing pad and its settings.
With only one music trigger enabled, Deck stays quiet when it cannot tell why a track changed. Enable both to see changes even when a player provides no timing.
Switching the default playback device in Mixer also changes the default for calls. The switch-back action sends both to the previous playback device. If you used a separate call output, select it again in Windows.
The frame graph needs RivaTuner. When Deck draws the overlay, it keeps your graph settings for later and shows numeric readings. If a program move stops midway, check both exception lists.
If an app restarts before you confirm Apps to close, review the list again. If Deck cannot read the backup folder, check folder access and select Try again.
When setting up boss detection, select the health bar and mark the name before saving. Reset all counts moves your history and boss notes to a backup. It keeps your settings and learned screens.
If Deck cannot tell which game copy is running, check the installation folder in Switch game before editing its profile.
Preview shows incoming file changes on this PC. Outgoing changes and whole project or session removals are outside the preview. Sync checks files again before making changes.
If Deck cannot save Stop sharing, the folder stays shared. Check folder permissions and disk space, then try again.
You can turn off automatic fitting even when the PC can’t currently fit its display. If the phone reports no confirmation, check the PC monitors before trying again.
Browser uploads check the file before sending it. An upload started in an older browser version may restart once. If a PC clipboard request times out, reconnect before retrying. If the browser mic stops because no audio went through, check the connection and start it again.
Changing whether the phone is your PC’s default mic takes effect the next time you start the phone mic.
After you choose a CPU or GPU profile in a phone browser, Deck waits for the PC to confirm it. If the wait times out, check the active profile before trying again.
When your phone is offline, a shortcut can wait up to five seconds to connect. If you lose the connection during a command, check the PC before repeating it.
Open **Sound → Soundboard** on Android to use your phone as a pad controller. Tap a sound to play it on the PC. Once the PC shows it playing, tap it again to stop. Search, show favorites or change pad size at the bottom. **Stop all** stays above the pads.

In **Audio → Mic** or **Soundboard** on Windows, use **Listen on** to choose your headphones. Enable **Hear myself** for local mic monitoring. The five-second test checks the input level without playing it back. To use the processed voice in Discord, select **CABLE Output** in Voice & Video → Input Device.

On Android, the mic tile opens Sound → Mic when it needs recording permission. If capture stops after an interruption, check the phone’s microphone permission and the PC connection before starting it again.
The Android app checks file contents before uploading. Large files can take longer to prepare. If a file changes during transfer, select it again. Partial uploads started on earlier versions start over.
In Android Stats, gaps mean a reading was unavailable. When you choose another audio output, wait for Deck to show the new device before adjusting the volume. Check the PC name and address above your screenshot before sending.
On Android, Disconnect keeps your PC saved. Forget removes it from this phone. If readings stop arriving, the dashboard shows how old they are.
On the PC, open Connections → Phone. Choose At home or Away from home, then Show pairing code. Scan it or choose Copy link for manual entry. If you can’t save the pairing in your browser, scan again the next time you open it.
Select At home or Away from home before revealing a phone code. Switching routes hides the code. Making a new code disconnects existing phones. Hiding a code alone leaves it valid.
Choose Identify to match each screen to its number in Display. Mirrored screens can share a number. If you just reconnected a screen, check the refreshed list and select Identify again.
If Deck can’t verify your new resolution, orientation or refresh rate, it asks Windows to restore the previous settings. Closing a list of pins and mirrors leaves newly opened ones alone.
Screen colors use 8-bit values. Bright areas on HDR displays may look different. Press Esc to cancel a selection. Up to eight pins and mirrors can stay open together.
Drag horizontally or vertically to measure a line. The ruler includes the first and last pixel. If copying fails, check Recent captures for text and measurements or the saved colors for a picked color.
Turning an alert off resets its timer and keeps any remaining wait from the last alert. The notification editor lets you test, replace or remove a saved address. If Deck recovers damaged PC transfer settings from an older copy, pair again and confirm which PCs to trust.
For a missing in-game overlay, check Show overlay under Gaming → Performance overlay. Live FPS means that Deck receives frames. For a borderless game you can also select Deck as the renderer for that program.
An equalizer configuration can be saved even when the selected device is disconnected. Check the output and Equalizer APO status before relying on it.
Use Test (5 s) and speak normally. A test with less than three seconds of recorded input asks you to retry. Hold A/B to hear a stage bypassed and release it to restore processing.
Apps and calls can use different microphones. Undo checks the current input before switching back. If Windows can’t confirm the change, check the microphone assigned to that role.
When you send audio to voice chat, Deck checks the destination again after you confirm. If the device or route changed, check the current output and try again.
If a battery read stalls, Deck marks the previous level as last known and retries. The device may still be awake. Forget removes its saved choices, picture and last level.
When a controller preview fails, select Retry preview. Controller Test clears stalled readings and retries automatically. Reconnect an unavailable monitor or choose a different display.
Deck Bar can keep showing other widgets if a device stops responding. Use Undo that fix after marking a fight as Not a boss. For a win or an abandoned fight, review the result in Death Counter.
If a new death replaces the pictures you were reviewing, open the latest pictures and select the screen again.
If moving a program fails, Deck tries to restore its previous overlay rule. Check both lists if Deck reports that recovery failed.
When you select an older session, it stays alongside up to six recent sessions for that game.
If a game profile shows an unavailable device, reconnect it or clear just that choice. When changing a save folder, stay on the same game until the picker closes.
In Hardware → Sensors → Graphs, switch to Table and choose Copy table as CSV. The copy uses the displayed units and relative sample times. Continuous logging still records original units.
If Deck finds two devices with the same OpenRGB identifier, it skips both until it can tell them apart. Copying a sensor view preserves any painting you did while waiting for the picture.
If a GPU memory speed is unavailable, the editor shows your saved value and the nearest supported speed when one exists. You can remove the saved speed without changing the rest of the profile.
If a shortcut field closes while Deck is checking a key, reopen it to confirm the assignment. GPU readings pause briefly when Deck switches graphics cards.
Short bursts above a sustained limit can be normal. If you edit a CPU profile while its trial is ending, Deck keeps the new changes open for review.
If Deck says it saved a CPU profile but couldn't refresh the list, reopen CPU to check the latest settings. If saving failed, your draft stays open.
If Fans reports that the controller is unavailable after a restart, its last speeds are unconfirmed. Check unsaved edits before restarting Deck.
If you change a scheduled fan preset while a save is pending, save the newer edits when the first save finishes. Deck keeps them on the same rule.
On Keep awake, Refresh list checks which programs and devices are asking Windows to stay awake. Stopping a Deck session leaves independent requests alone.
If a custom FPS target fails to save, the number stays in the editor. Choose Apply target to retry.
In Session reports, open a slowdown to see nearby focus changes and Windows events. Negative times mean before the slowdown and positive times mean after it began. Choose All sensors to compare readings.
If a report says No verdict, check how long Deck received frame readings. Shader cache activity near slowdowns is a clue and cannot establish the cause.
When game mode ends, check any apps Deck asked Windows to reopen. If an app is still missing, open it manually.
If a backup is still running, let it finish before restoring or deleting a copy. Check Saves for any error, then review the list before retrying.
Close the game before restoring. Deck copies current saves first and checks that it can prepare the full backup. If replacement stops partway through, review Before restore before retrying.
Save work before using Apps to close. Deck asks again if the selected list changes. Background programs may stop without prompting. Close now leaves apps closed. After a game, Deck tries to reopen apps it closed unless they’re already running.
Open Session changes while playing to compare Deck’s choice with the selected CPU and GPU profiles and see which apps stayed open.
Automatic game profiles wait for the same game to stay in front for several seconds. If Deck loses track of the game, you can still review session changes or stop game mode.
Use the arrow beside a changed option to follow the default again. Use default settings resets the selected installation. If two games share a name, check the source and destination folders in Copy from.
Choose Add a game and select its program. A new pick stays in the list for this visit. Change a profile setting to save it. Not a game stops automatic detection for that filename in every folder. To undo it, open Other game folders and remove the filename from Excluded programs.
If you have multiple copies of a game, check the folder above its name in Game Profiles. Type in Switch game, use the arrow keys to move between matches and press Enter to open one. Escape closes the picker.
Death Counter shows local dates in History and CSV exports. A session crossing midnight appears on its starting day. Each day gets its own share of time and deaths. Estimated sessions can include attempts saved after the last play checkpoint.
While a fight is open, choose Recent sessions to compare past attempts or Current fight to focus on this fight. Choose Corrections under Events to find edits.
Combining boss names also combines their attempt charts. History keeps the original names in the event list. Marking a fight as a non-boss keeps the deaths in the game total.
If Deck accepts a counter change but can’t refresh the total, check History before repeating it. Reopen a correction if the game or history changed while you were editing.
When automatic detection is unavailable, use Add death. If frames stop arriving for ten seconds, Deck waits five seconds before trying to reopen capture. You can still count manually.
You can use Death counter while game art loads. If Deck can’t load a game you pick, it keeps the previous game selected.
In Performance overlay, a dash means a reading is unavailable. The frame graph returns when fresh samples arrive for the current game.
Game profiles checks protection again when a launcher hands off to a different program. You can leave Performance open for a retry.
In Game profiles, Target FPS compares a protected game’s available FPS with your saved target and shows the 1% low when available. If two installations share an executable, Deck omits the comparison.
Pin a session to use it as the baseline for that game. Pinning another session replaces the previous choice. If all 50 Before and After steps are open, finish one before starting another.
If Deck can’t save a session name or pin, the previous value stays in place. Check free space and folder access, then try again. If Before and After can’t load its steps, choose Retry.
If your timed runs don’t load, choose Retry. Pick two different runs to compare. Deleting an active run stops it and removes the result after confirmation.
If Deck says two sessions aren’t comparable, check how much play was recorded. Each session needs at least a minute of readings covering 60% of play. Timed runs need ten seconds and 60% of their scheduled length.
If a session says “No verdict” after monitoring paused, Deck couldn’t tell how the game ran during that pause. You can still inspect the recorded frames and events.
When hitches repeat at a regular interval, the report checks whether the same device was active near at least three of those hitches. Timing alone cannot prove the device caused them.
When you switch away from two open games, Deck keeps following the game it can still identify. If neither match is clear, bring the game you want to the front.
If the overlay is waiting for frame data, the game can still be running. For protected games, Deck preserves your choices and leaves game priority and automatic Target FPS power adjustments off.
Open Gaming → Session reports and choose See readings. Compare the typical frame time before a slowdown with its peak. For merged slowdowns, check the time beside the selected reading. Busy disk traffic may be unrelated to game loading.
Click the battery tray icon for the latest reading. A dash means no current level is available. Open Devices takes you to the battery settings.
Press Ctrl+K to search from any page. Use Back to return to your expanded search results. Clear the search to see the current page.
In Connections → Network, use Data per app for older totals even when recording is paused. A router with no reply has no measured delay. Try the check again if a transfer failed.
Record lag checks the network path separately from app traffic. If Windows can’t report app traffic, ping readings can still help narrow down a slowdown. They don’t measure the game server itself.

Choose one test in Network › Tests. You can also search for Live ping, Speed test, Lag while busy or Trace the path to open it directly.
Trace the path shows how many hops answered. A hop can ignore pings while still forwarding traffic. Stop keeps partial readings.
Choose Open page beside a network test in Activity to see that test. You can follow Baseline, Download and Upload while visiting other pages.
Select two saved results in Lag while busy to see how much extra delay each transfer added. The arrow goes from the older test to the newer one. A missing reading means Deck couldn’t measure that direction.
In Lag while busy, Starting means Deck is waiting for the test to begin. Leaving the page dismisses a warning. Use Cancel to stop a running check. Test data is limited to 185 MB down and 100 MB up, plus network overhead.
In Connections → Network → Tests, Lag while busy compares delay before a transfer, during downloads and during uploads. Each stage shows the median delay and ping count. Cancel stops the test. Slow responses can extend the usual 20 seconds.
Before a network test, Deck warns if it recently received audio from your phone’s microphone. Other apps’ calls can still be affected even when Deck shows no warning.
Check Keep awake for the latest battery and Windows wake information. Timers and Plan skip those checks.
In Storage → Drive health, the shaded band shows temperature lows and highs. Choose Raw readings to see individual samples. The chart leaves gaps longer than 20 minutes blank.
If saving a Deck Bar change fails, check the restored list and try the edit again.
In Deck Bar, expand an available widget to customize its title and size before adding it.
Use the arrow keys to move between available choices. Collapsed groups are skipped even while fading away.
If an available choice changes while a menu is open, reopen the menu to see the updated list.
Choose the CPU profile to switch to when plugged in and another for battery power. Cancelling a GPU profile switch keeps your draft.
If the previous setup stops before replacing Deck, Deck tries to restore your earlier automatic update pause. Check About before retrying if Deck warns that it couldn’t save the pause.
If Deck is slow to respond to a shortcut, check the running app before trying again. The original request may still finish.
Automatically fit the PC to this phone remembers what to try on connection. Read the message beneath it to see whether the PC changed its displays. You can turn off the preference even when the virtual display is unavailable.
After returning to the browser remote, wait for fresh PC status before trying a control again. Pending volume changes are cleared when you leave the tab.
Opening an older layout keeps your saved copy in place. When you edit it, check the save message before closing the page.
If another app pauses the browser mic, the indicator resets. If capture stops, start the mic again when you are ready.
After a sound interruption, Deck waits for fresh audio. Screen video can keep playing while the browser waits for sound.
If you switch away from the browser or lose the connection, press the controller buttons again when you return.
When you switch monitors on your phone, the browser waits for a fresh picture. If the PC locks, unlock it on the PC to resume viewing.

When the screen connection changes, the Android viewer resets its playback statistics and waits for a new picture.

Refresh devices checks Deck’s latest battery readings. If your device is working but the level is unavailable, Deck may still be waiting for its next battery report.

If the current plan changes during scheduling, review the plan shown in Power & time before trying again.

If the browser shows a privacy warning and you’re unsure which PC it reached, close the page and pair using the Deck Android app.

If another power plan is active, Deck asks before replacing it. When Deck can’t confirm the change, check Power & time before scheduling again.

If Activity can’t refresh, it hides Undo until it can load the list again. Review any skipped changes before trying again.

To send files to another PC, search for **send file** and choose **Send**. Opening the page leaves the transfer up to you.
Refresh Windows settings before applying a preset if a choice is still being checked.
On Android, check every shortcut in a macro. Deck skips the whole macro if a shortcut is incomplete or the sequence exceeds 40 steps.
If sensor history cannot be read, Deck keeps new readings in memory. Check history.json and its backup before restarting.
Costs use recorded intervals and the saved price. A stale history notice means the previous totals remain visible while Deck retries.
Retry save if Clock Contrast reports a failed change. On Placement, press an arrow for a 5% step or Shift with an arrow for 1%.
If Deck can’t confirm the previous window, use Ctrl+V in the intended app. If the clipboard changed, copy the item again.
If Discard changes fails, try it again while editing. Only outstanding changes are retried.
Press Escape to leave results. Currency answers show when Deck retrieved the rate. Cached rates may be out of date.
Review the selected parts before restoring. They replace the current settings on next start. If Deck reports that the backup is too large, review a smaller copy. Check support reports for private information before sharing.
A speed test can download up to 185 MB and upload up to 100 MB. App totals cover up to 12 top apps. Recording starts with a baseline reading.
If a drive number changes, review the selected drive again. A stopped copy may leave a partial folder. Keep your original files.
If the cooler preview stops receiving frames, Deck clears the old reading and retries automatically.
If the selected window closes or changes owner, select another window. Display schedules accept up to 24 distinct times. Use 0 for no idle dimming or at least half a minute.
If a sound has no outputs selected, edit it and choose who should hear it. Save applies volume and output changes together.
Selecting a playback device in Deck changes the Windows default for apps and calls. To change just one app, use Mixer → Devices → App routing. Choosing the virtual cable may send that app to voice chat.
If two devices share a model, Deck uses Windows device identifiers to tell them apart when available. Time left disappears while charging or when there’s no recent discharge estimate.
When a game has a renderer exception, the preview reports which renderer is active. Reordering readings keeps sensors from disconnected devices in the saved list.
If Deck can’t compare two sessions, check the game version, frame cap, display mode and whether the PC was plugged in. An event logged after a hitch may be a consequence. Target FPS reduces limits when there’s headroom. It can’t override a lower frame cap.
Search games by name, program, folder, store or tag. If two games share a program name, check the folder shown in the picker. Both use the same save folder setting. The restore dialog shows the destination and warns if the original folder differs.
If two computers share a name, check the address beside the name before sending. If you switch recipients, cancel the old folder review and choose the folder again. A wake signal can take a minute and cannot confirm the computer started.
To test drift, switch the overlay to Controller, turn off demo input and leave the sticks untouched for five seconds. If you reconnect the controller, start a new measurement. The Keys tab changes what appears on screen and leaves game bindings alone.
If Deck bar has no available widgets, choose Choose widgets to edit the layout. To open the bar with a controller, hold the selected combination while a game is in front. A hot corner opens Deck itself.
In Gaming → Death counter, open Games to see presets. If the detector is waiting, bring your game to the front. Use +1 to count a missed death. Overnight play is split by date in History. Open the starting date to see the full session.
To restore a saved version, check its date and destination. Review the sync log after requesting a restore or deleting a session. A later sync may send restored files to other PCs.
In Project sync, Preview changes lists incoming changes on this PC. Look at replacements and removals first. Sync checks files again, so a later run may differ.
Switching tabs on your phone keeps unsent text for the same PC. Copy important drafts elsewhere before switching PCs or closing Deck.
In Android Quick Settings, wait for fresh PC status before changing Game mode or Keep awake. While phone audio is running, the connection notification gives Stop controls priority. Your chosen shortcuts return when audio stops.
If Deck cannot confirm the display layout after you stop viewing, check the monitors on your PC. Deck keeps the saved layout for a recovery attempt at startup.
When another device saves the layout you are editing, check both versions before replacing one. If you leave the phone page during a confirmation, start that action again when you return.
If an old Mute shortcut reports that Voice changed, open Voice and check the current state before tapping again. Clean and stop also unmutes your mic.
Files sent from your phone go to Downloads → From phone on the PC. If a file with that name already exists, look for the saved name in the confirmation. Check this folder before resending after a connection loss.
Use Copy on PC to send text and Open on PC for a full web link. If Deck says a command is taking longer than expected, wait for its result and check the PC before repeating it.
In Connections → Phone, turning off power commands cancels pending requests. Lock and screen off remain available. With approval on, a request expires after 30 seconds.
Keep phone pairing links private. Hiding the code leaves it valid. Make a new code to disconnect all paired phones, then scan it on the phones you want to reconnect. If saving fails, keep Deck open and resolve the settings warning before restarting.
In Storage → Disk space, select a drive to start scanning it or choose Scan a folder to limit the scan. Drive health shows the last recorded temperature and the SMART thresholds reported by the drive.
In Hardware → Sensors, open CPU and GPU history to compare interval averages or peaks. Gaps mark missing readings. “Last” is the most recent reading available for that device in the selected period.
In Hardware → Fans, Compare all fans places current readings side by side when space allows. A fan can keep spinning at a 0% control signal. This PC shows saved weekly disk space in GiB. Storage shows decimal GB and TB.
If Deck reports a missing microphone, reconnect it or select an available input in Audio → Mic. An app using CABLE Output alone does not confirm that sound is reaching it.
Mic shows which input Automatic selects. If your saved microphone is unavailable, reconnect it or choose another input.
Click Find in Deck to see pinned pages, recent pages and Windows tools. Type to search. Use Back to page to leave shortcuts.
In Gaming → Session reports, choose a recent session by date and time when FPS wasn’t recorded. Game mode runs lists missing readings separately.

An average FPS reading can survive without the frame times needed to detect stutters. Open **Why frame times are unavailable** for the breakdown. If Deck has neither, **FPS unavailable** explains what was recorded. The FPS shown by Deck’s own overlay is separate from the RivaTuner readings used for saved reports.
Hover over a sidebar group or focus it with the keyboard to see its pages. Press Escape to dismiss the hint.
Some controllers report Empty, Low, Medium or Full. Home shows these levels in bars and only displays a percentage when the device reports one.
Device batteries separates current levels from recorded readings. If a controller stops reporting, open Controller → Battery for its saved samples. A missing reading alone can’t tell you whether the device is asleep.
In Devices & lights → Lighting, Pause preview freezes the diagram and effect samples while you compare settings. The lights on your PC have a separate on/off button.
In Settings → General → Sidebar, choose Arrange to move groups and pages. To keep an older order, choose Use previous order before moving anything.
In Audio → Mixer → Playback, look beside app volumes for Chat mix. If Equalizer APO is installed, Chat mix moves below app volumes to leave room for the equalizer.
If Deck still has a previous layout, it asks before a move replaces it. To start from that layout, choose Use previous order in Settings → General → Sidebar.
Home and Game profiles use the artwork available for each game. Portrait covers sit to the right of the title.
- L1374. Do not stack transform-based presses over the Orbit scale and release. Keep the keyboard and reduced-motion cases covered.
- L1373. Keep the main selection indicators in orbit.css and shared switch, dropdown and segmented button visuals in controls.css. Retire conflicting rules at their source.

Try Ink for a navy background, Tide for teal, Cocoa for a warm dark surface or Linen for a light one. Choose your accent separately. If Deck recognizes a sidebar from the old layout, Settings → General → Sidebar lets you use the previous order.
In Settings → Search, use Try again to check a failed status read. Refresh scans the listed folders again. Turning file search off keeps your folder list.
In Settings → CPU and GPU, pick separate profiles for battery and plugged-in use on laptops. Keep current leaves the active profile unchanged. Memory cleanup requires administrator access.
In Settings → Notifications, set NVMe warning levels by slider or number. Open Temperature warnings by drive for individual drives. First network use needs a week of history.
In Settings → Data & recovery, select Review beside a pre-update copy to inspect its contents. To export clipboard history, allow it in Backups, select it in Export my setup and turn on Include secrets with a password of at least 12 characters.
In Settings → Connections, open Review actions and search by name or command. Copy command works with Deck links off. Review shortcuts opens the assignments in General.
In Settings → About, choose Review report to inspect the text before copying. Saved reports can also include private crash attachments if you opt in.
Choose Reset units in Settings → Appearance to restore MHz, Mb/s, °C and MB. A retry after a partial failure touches only the remaining changes.
To pair without camera access, choose Enter the link by hand. In Deck on the PC, open Connections → Phone and choose Copy link. Keep the link private.
In Android Settings, Disconnect ends the session and keeps the PC saved. Forget removes the PC from this phone. Check the address before confirming if two PCs share a name.
On Android, the time under the PC name tells you when your phone received the readings. A dash means the PC did not supply a usable value.
In Android Stats, choose CPU, GPU or Memory to view the last minute. Gaps mean readings were unavailable. Choose Large numbers for a second-screen display.
Open the bell to read notices. Dismiss hides a notice on this phone. Delivery opens Android notification settings. A question that needs an answer appears separately.
In Android Profiles, choose Customize CPU or Customize GPU to show, hide or reorder shortcuts. Switching changes the PC. If the phone cannot confirm a switch, check the active profile before retrying.
In Android Mixer, select Device to change outputs. Channels chooses which app sliders appear here and in the Quick Panel for this PC. An ellipsis beside a level means the phone is waiting for the PC.
Choose a duration in Timers and tap Start. Deadlines use this phone’s time zone. Pause keeps the remaining time. Restart uses the original duration including extensions.
In Power, check the PC name and choose Review. Hold for one second to shut down or restart. With a screen reader, activate the button to open a confirmation. If the connection drops, check the PC before trying again.
Open Stream controls from the edge handle. Zoom with the slider or pinch. Fit to screen leaves Fill and shows the whole desktop. Choose Auto, Bottom or Side for the keys toolbar.
In the landscape gamepad, tap Edit after the layout loads. Drag a control and use Smaller or Bigger to resize it. Reset all changes the draft. Save sends it to the PC. Cancel discards the draft.
In the keyboard editor, Hold follows your finger, Tap sends a short press, and Latch stays down until you tap again or leave the controls. Assign a game in Layouts to choose which keyboard opens for it.
In Send, use Pause or Cancel on a queued file. Resume continues a paused transfer. If the phone loses access, dismiss the error and share the file again.
Empty the Recycle Bin separately from moving old installers so the installers stay recoverable. After stopping a scan, rescan any unmeasured categories before selecting them.
An incomplete scan means Deck couldn’t check every item in that category. Deselect it to continue with other categories, or retry after checking access.
In Disk space, an interrupted scan shows the files Deck could read. Scan again for a complete comparison. Use Show all scans to reach older locations.
Installed apps keeps separate registrations with the same name. If refresh fails, the last list stays visible. Held updates stay out of Select all.
Deck shows the version and location when available before uninstalling. Saving a Store download leaves the update available.
If Store downloads are unavailable, choose **Retry downloads**. A failed scan labels any previous results. You can retry a saved undervolt profile after a test record error without adding an identical copy.
If Deck cannot open your saved timers, it retries every five seconds. Startup Watch keeps Undo when a registry entry or startup folder is temporarily unreadable.
Deck waits to confirm task activity before a task-based power action. A scheduled volume change waits until Deck can read the original level for Undo. Refreshing Startup optimizer closes any pending confirmation.
If a device stops reporting, Deck shows when it last received a battery level. You can still use the device while Deck waits for an update.
Open **Gaming → Session reports**. In narrow windows, use **Choose session** to switch reports. The search field moves from the sidebar to the top when the sidebar shows icons only.
Open **Audio → Mixer → Devices** to pick an output for each app. Choose **Grid view** to compare outputs across apps. Choose **Default** to follow Windows.
In **Audio → Mic**, choose **Filters** to adjust a stage or **Effects** to edit a preset. In **Soundboard**, choose **Play with keys** to trigger the first nine playable sounds with 1–9. Press Esc to exit key mode.
In **Devices & lights → Device batteries**, select a device to see its battery history and change its alerts or picture. **No data** means Deck has no current level. The device may still be awake.
In **Controller → On screen**, choose a corner, then use **Fine position** to adjust the offsets. To set a separate position while playing, enable **Own position per game** and use **Move / resize**.
In **Lighting**, pick an effect and adjust it below the gallery. **Stop preview** pauses the animation in Deck. **Turn lights off** controls the actual lights. In **Cooler display**, select a sensor on the preview or use its switch to hide or show it.
In **Hardware → Sensors**, select a device and a reading. **View history** opens its five-minute graph. Use the graph menu for recorded history, the sample table or your saved layout. In **All sensors**, turn on **Metric cards** to compare readings side by side. Column and chart display choices last for this session.
Under **Hardware → Sensors → Alerts**, choose **Edit** to change a rule. **Close** keeps your draft while you review other rules. Choose **Apply changes** to save. Quiet during games holds local notifications only.
In **Hardware → CPU** or **GPU**, select a name under **My profiles** to compare targets with current readings. Choose **Use** to apply it or **Back to current** to leave the comparison.
Under **Hardware → Fans → Curves**, adjust the output at each temperature with a slider or drag the chart points. A shared curve affects every fan assigned to it. Use **Run preview** to simulate a temperature change before applying the draft.
Under **Hardware → This PC**, choose what to include before pressing **Copy specs**. Monitor names start off. You can also leave out the graphics driver version and free space by drive. The choices reset when you restart Deck.
In **Hardware → Crashes**, select an event to see the Windows record. **Session report** appears for an unambiguous nearby session. The timing and profiles alone cannot identify the cause. **Deck health → Copy summary** leaves out file paths and log messages.
In **Storage → Drive health**, choose a drive and open **Alerts** to set its temperature warning. **Copy & verify** keeps the original folders and requires a separate physical drive.
In **Storage → Disk space**, choose a drive or **Scan a folder**. Choose a folder name to open it or expand its arrow to stay in the current folder. Switch to **File types** for extensions or **Treemap** for the detailed map.
In **Storage → Clean up**, use the switch to include a category or select its name to inspect files. **Clear** resets your choices. **Locked files** shows apps using a file or folder. Save your work and close the file in its app before trying **End task**.
Under **Apps → App updates**, use **Update** on one row to update only that app. The button above the list updates all checked apps. Pinned and skipped versions stay excluded.
Under **Apps → Built-in apps**, select apps and choose **Review removal**. The review includes apps hidden by your search. If a removal fails, Deck stops and keeps the remaining selections. **Microsoft Store** lists saved downloads separately from updates.
Under **Apps → Processes**, choose Processes to see individual process IDs. Under **Startup apps**, select a row for the command Windows runs. Switches affect the next sign-in. In **Startup optimizer**, compare your latest Windows startup with the previous one or the usual time once Windows has recorded at least three.
Under **Power & time → Power use**, choose a currency and enter your electricity price per kWh. Changing the currency only changes the label. Leave the price blank to hide saved costs. Compare another rate under Gaming this month without changing your saved price.
Under **Power & time → Timers & breaks**, enter a duration like `1h30` or `90s`, add a label if you want one and select Start timer. Quick times start immediately without a label. Under **Shut down when…**, pick a trigger group, choose the condition and check the preview. Use Refresh apps if the program you want is missing.

**Report** shows a saved session. Pick a recent FPS bar to switch sessions for that game. **Live** shows the current or last monitored game. **Game mode runs** shows the changes Deck made. Use **Filters & options** to include sessions under a minute.

Select **See readings** to investigate the largest recorded drop. **Details** adds the 1% low, hitches and available hardware, focus and network events to the chart. **Table** shows individual samples. Events that occurred together can suggest what to test next. Timing alone cannot establish a cause.

Under **Gaming → Deck bar**, select a widget name to edit it, even when it’s off. Drag a widget or focus its name and press **Alt + ↑** or **Alt + ↓** to move it. **Show controls** previews the full layout. **Open Deck bar** opens or closes the real bar.

In **Gaming → Death counter**, select a bar to see how long that attempt lasted. **Trend** shows the recorded attempts together. In **History**, select a day to see its attempts. **Counted by** finds sessions that used the selected method and includes every death in those sessions. In **Games**, switch counting on or off for individual games.

In **Gaming → Game profiles → Apps to close**, use the switches to choose apps for games with **Close apps** enabled. Select a name to change suggestions. **Done** returns to your profile. **Close apps now** asks for confirmation. Save your work first.

In **Gaming → Performance overlay**, choose **Add readings** to browse unused sensors. Select an active reading to move or group it. **Detailed previews** shows the preset, arrangement and color examples without changing the overlay. **Behavior** contains renderer exceptions and shortcuts.

In **Gaming → Game profiles**, use **Switch game** to open your library. **Apps to close** sits beside the picker. Open **Saves** to manage backups. The size and retention limits apply to every game. Choose a game to see its save folder and restore history.

Choose **Settings → Appearance → Light** for a light background. You can change the accent color separately.

In **Edit Home**, point to a tile or focus it to see its size options. Use the arrow keys to move a focused tile and Shift with an arrow key to resize it.

In Session reports, choose See readings to inspect the largest recorded FPS drop or longest recorded stutter. A matching sensor reading is a clue. Check whether the same pattern recurs before changing a setting. A focus change can be intentional. Disk traffic includes every app. Compare the same scene with the game in front and optional downloads paused.
Startup watch keeps Undo visible after you turn off monitoring. Startup analysis distinguishes total runtime from extra delay.
If Deck accepts Cancel during startup analysis or a game server ping, it discards the result even if the check finishes at the same time.
Active timers and stopwatch laps follow elapsed time when the Windows clock changes. Stand-up reminders wait until you leave a game or full-screen app.
If Deck cannot clear a saved power action, check the warning before restarting. A canceled action may still be saved.
In Search settings, Restore power plan replaces your current Windows plan with the one saved before the chain. Cancel if you want to keep a manual change. If you leave the page or run another saved action, review the plan again. In Power, Check now leaves the last wake report intact.
Time rules use local time and catch up for six hours across midnight. A skipped task does not count as a completion. Interrupted tasks hold a power plan unless you choose to count failures.
In Processes, an asterisk means some readings are missing. End task checks the selected processes again after confirmation. Saved file check results appear after Deck verifies the file locally.
If Deck cannot read Windows tweak history, retry after access returns. Deck keeps the file and blocks changes that need it. If Windows replaces a requested registry value, review the newer value before undoing it.
If Deck cannot check a cleanup location, scan again after access returns. File type percentages use the whole measured folder.
After the PC unlocks, wait for a fresh picture before controlling it. Rotating the web viewer ends an active drag.
If the CPU core layout or saved profile changes, Deck keeps your draft and asks you to reopen the profile before applying it.
Opening Afterburner import again returns to your current preview. Cancel it to read new profiles.
The GPU page distinguishes selected profiles from confirmed settings. If the selection changes while editing, reopen the editor before saving or testing.
If a profile import cannot be saved, retry in the same preview. Deck checks the source again and skips profiles it already added. A temporary error checking the recovery watchdog appears separately from a confirmed stop.

If Start again cannot reconnect to the same fan controller, Deck keeps fan control stopped. Restart Deck if the controller or channel list changed. A watchdog receipt confirms only that the recovery worker started. Check Deck health for failures.

When a game preset cannot be saved, Deck skips that preset and leaves the game’s other PC settings alone.

If Deck cannot verify the minimum CPU clock backup, keep your data and check Windows Power Options. Deck will not substitute a different plan.

Apply temporarily shows the previous Windows plan during the CPU trial. If you switch plans yourself, Deck leaves that plan selected. CPU limits show sustained and burst power separately. A requested value can exceed what the firmware accepts.

If Reset reports a missing graphics card, reconnect it and retry. Deck keeps the profile selection when it cannot confirm the reset. If the saved OpenRGB colours cannot be verified, Deck pauses control to protect the backup.

Screen fitting follows the phone that opened the screen. When resuming a transfer, Deck checks the saved file contents. Older receipts without a content check can require a fresh transfer.

A stopped restore checks for later edits before resuming. If Project sync reports a previous copy, compare the file ending in .previous.ccsync-tmp with your current file before you retry.

Launcher Undo shows which Windows power plan will return. Refresh the remote before editing a schedule if Deck says it changed. Run local setup from your own signed-in desktop.
When Deck cannot check a saved installer, it keeps the files and stops rollback. Retry once the files are accessible. A slow installer can continue after Deck shows a delay warning.
Game servers ranks fresh replies only. A region that could not be tested is separate from one that received no reply.
In Lag spikes, select a two-hour block to see its newest spike. Select it again to cycle through the others. The small marks show half-hour intervals. You can record connection quality without recording data per app.

Connection shows the local IPv4 address separately from public ping history. Refresh the public IP after switching VPNs. Hide removes it from the page.

For small text on your phone, choose Sharp in Screen settings and check Maximum picture width. This limit stays in effect when you change presets. Actual resolution depends on the PC display, decoder and connection. When the PC locks or playback stalls, the viewer hides the picture and pauses pointer and keyboard input. If the phone struggles to play video, Deck can lower resolution in steps and raise it again after steady playback.
If the undervolt test loses contact, use **Retry** to check its status or **Stop test** to request a stop. Importing from Afterburner keeps your startup profile and overlay unless you select replacements.

| | |
|---|---|
| **CPU** | Built-in modes (Performance, Balanced, Quiet, Saver, Low power), the same on every PC. Profiles built on real Windows power plans plus extras: P-core / E-core clock caps, PL1/PL2 power limits, a minimum-clock lock with a heat guard, turbo-ratio overclock on unlocked Intel chips. |
| **GPU** (NVIDIA) | Built-in modes made for your card (Performance, Balanced, Quiet, Efficient, which holds the core at the fastest speed it reaches at its lowest voltage, a Saver that also lowers the memory speed for the most frames per watt, and Low power, Lowest power and Minimum below it for lighter games), one click each, with **Measure this card** to find your card's own speeds for all of them. Switching profiles in a game is safe (no driver resets), and the modes fold away with one button or sit behind one "Modes" row in profile lists. Afterburner-style profiles: power and temperature limits, clock offsets or a full voltage/frequency curve editor, core and memory clock locks (to go below the lowest power limit), voltage, fan curve. Imports your Afterburner profiles and hotkeys. A crash guard starts at stock after an unexpected restart. |
| **Fans, Lighting, Cooler display** | Super I/O fan control (Nuvoton, ITE) with curves, fixed speeds, presets and optional per-fan Step up / Step down rates; MSI Mystic Light and Kingston Fury RGB, with an animated fan-by-fan preview of each effect; USB LCD coolers. Fans always go back to the BIOS when Deck quits, and a small watchdog gives them back if Deck is ended from Task Manager. |
| **Sensors** | Read-only Heat check with measured findings and missing signals; 5-minute graphs for temperature, load, power, fans and frametimes (average, 1% and 0.1% lows); every reading with min / max / average; heat alerts; CSV logging. |
| **Drives** | The health of every HDD and SSD (S.M.A.R.T.): temperature, hours, data written, wear and warning signs, with history and optional alerts. |
| **This PC** | What Deck found in the PC (processor generation, built-in or card graphics, laptop maker) and, in plain words, what it can and can't control there yet, and a support report (copy or save) that answers "what is this machine and what did Deck find" without personal data. |

### Windows

| | |
|---|---|
| **Windows tweaks** | 193 entries in 19 categories. From Win11Debloat and Chris Titus Tech's WinUtil, each checked, plus Deck's own. Every switch shows what Windows is set to **right now** ("Partly" when another tool set part of it), what it changes, its risk and whether it needs Explorer restarted, a sign-out or a restart. Undo restores recorded settings, one by one or all at once, even months later. Irreversible effects, such as deleting Recall snapshots, cannot be undone and are called out before applying. Deck notices when a Windows update changes a tweak back and offers to apply it again. Presets (Privacy, Clean Start & taskbar, Gaming, Quiet Windows) and "Recommended" open as checklists you can untick, and a restore point is offered before Advanced tweaks. Options that don't exist on this Windows or this PC are hidden. |
| **Apps** | Everything installed, with Windows' own uninstall (then a list of what it left behind, for you to pick from) or **Review removal** to choose leftover folders, registry settings, shortcuts and services to clear (backed up first). Also finds apps missing from Windows' list and half-removed ones. Built-in apps (Clipchamp, News, the Xbox apps…) can be removed and reinstalled; Edge and WebView2 are never offered. |
| **Store apps without the Store** | Updates for your Store apps (from Microsoft's servers or through the Store), stoppable and resumable. Like store.rg-adguard.net: search the Store, then **Install**, **Download** the package files, send them to a download manager (FluxDM), or copy the links. Files come straight from Microsoft's own servers, only the ones this PC is missing (usually just the app), checked against Microsoft's checksums, in 8 parts at once with progress, speed and time left; a cancelled download carries on where it stopped. Free apps only; desktop apps from the Store install with winget. |
| **Arrange windows and Display** | Window pinning, see-through windows, FancyZones-style snap zones and workspaces; display resolution (with a way back), scale, orientation, refresh rate, brightness, contrast and the monitor's own settings over DDC/CI (sharpness, colour preset, colour gains, volume, input), NVIDIA digital vibrance, HDR, screens off, and a dark/light schedule. |
| **Clean up and startup** | A WizTree-fast disk space treemap (reads the NTFS file table directly), Clean up (caches, leftovers, Clear RAM), startup apps with Task Manager's own switch, processes with optional safety checks (signer, antivirus engines, Defender, and VirusTotal with your own key; sort by risk), and Tools: colour picker, text from screen (OCR), ruler, locked files, Windows panels. |

### Your other devices

| | |
|---|---|
| **Phone remote** | Open the PC tab in the Android app to control playback, adjust volume, use shortcuts and check system readings. Play opens your controller or keyboard. The browser version has PC, Screen, Sound and Send tabs along the bottom or on the left in landscape. Scan the QR code to use it on your phone. It supports media, volume, profiles, timers, power plans, shared files, and text, links and files sent both ways. At home, or from anywhere through Tailscale (free). Choose who can connect, at home and away. The phone key never travels over the network; each request is signed, and the page also opens over https. |
| **Screen on your phone** | See the PC's screen in the phone remote (H.264 or JPEG, up to 60 fps, adapts to a slow line), with the PC's sound, and optionally control it: taps click and the phone's keyboard types. Off until you turn it on; control pauses while a game is in front unless you allow it on the phone. The phone can also be just a controller, with very little delay (several phones are several players), or a keyboard and mouse of your own design: keys, combos, a trackpad, scrolling, typed text and macros, with layouts per game. |
| **Virtual display** | Optional: a free, signed virtual display driver, so the Screen view and remote desktop work with the monitor unplugged or the lid closed. Off, on by itself while no monitor is connected, or always. |
| **Phone as speaker or mic** | The phone plays the PC's sound (the PC's own speakers can stay quiet meanwhile), or its microphone becomes a mic on the PC that Discord, games and recorders can pick (through VB-CABLE, free; Deck sets it up). Optionally the default mic while the phone talks, and put back after. As a speaker it can keep playing with the phone's screen off, about a third of a second behind over Wi-Fi. |
| **PC to PC** | Send files, folders, installers, apps and your Windows setup (look and feel, and your tweaks, each undoable there) between your PCs running Deck, at home or over Tailscale. Each PC has its own key; installers from another PC always ask on this one. **Share links** send a file or folder to anyone, opened in any browser. |
| **Remote desktop** | See and control the PC from your phone or another computer with RustDesk (free); Deck installs and sets it up. |
| **Project sync** | Keeps workspace sessions, memory, settings and MCP servers the same on your PCs, and can copy project folders and install programs another PC has. Incoming settings that could run something new wait for review. Optional older copies per item, with size and age limits; large deletions and batches where every file looks changed wait for review. Off until you turn it on. |

Settings holds every preference in one place, in parts listed on the left (General, Features, Appearance, Search, CPU and GPU, Notifications, Data & recovery, Connections, About), with a box to find a setting. Home tiles are in Edit Home. Phone keeps connection, sharing, screen and audio controls together, with longer setup opening inline.

When you change a tracked preference, **Saving…** means the write is pending. **Saved** confirms the file was written. **Not saved yet · Retrying** means Deck is using your choice and will retry while open. **Save unconfirmed** means no result arrived in time. A rejected change returns to its previous value.

If you quit from Settings while changes are pending, Deck waits up to five seconds. If it cannot confirm the save, cancel to stay open and retry. Quitting anyway may lose recent edits.

Deck carries your older Audio tab order forward. Reorder the tabs in Audio to replace it. Removing the last search folder keeps the list empty after restarting.

If **Check your settings** appears, Deck will explain whether it loaded a backup or started with defaults. Recent choices may be missing. If saving is off, close programs using the settings files, check folder permissions and restart Deck. If a newer Deck saved either file, update Deck first. Keep the recovery copies until you have verified your settings.

### Quality of life

- **Opens where you are:** rest the mouse in the top-left corner (off over fullscreen games), click the tray icon, use the Start menu, an optional hotkey, or the phone.
- **Every hardware setting has a ?** that explains what it does, why you'd change it and what to watch out for. Pages hide themselves when the PC has nothing for them.
- **Activity:** the button beside search keeps current changes and their **Put back** actions separate from recent results and notifications, with timestamps and unseen failure counts.
- **Set up Deck** by picking what you want to do on Home. Review the suggested pages and turn individual pages on or off. **Skip setup** keeps the default layout. Reopen setup in **Settings → General → Choose features**, or use **Settings → Features** to change just one page. Hiding a page leaves background tasks running.
- **Puts things back:** Game profiles, tweaks, PC to PC setups and the phone speaker/mic undo what they changed, and after a crash Deck puts back what it had muted or switched.
- **Never in your way while gaming:** updates, Windows tweaks, app removal and hardware changes wait until no game is in front.
- **Looks after itself:** updates from GitHub (checked against their SHA-256), starts again after a crash or a graphics driver update, and the support report on This PC is one click away.
- **Fits any PC, laptop or handheld:** a low-spec mode for older PCs, touch-friendly controls on touchscreens and handhelds (ROG Ally, Legion Go, MSI Claw, Steam Deck and others), and nothing tied to one brand of board.

<table>
<tr>
<td><img src="docs/screenshots/sensors.png" alt="Sensors graphs: temperature, load, power and frametimes with 1% lows"></td>
<td><img src="docs/screenshots/overlay.png" alt="In-game overlay settings with a live preview"></td>
</tr>
<tr>
<td><img src="docs/screenshots/gpu.png" alt="GPU page with profiles and live clocks"></td>
<td><img src="docs/screenshots/fans.png" alt="Fans page with a draggable fan curve"></td>
</tr>
<tr>
<td><img src="docs/screenshots/tweaks.png" alt="Windows tweaks: Windows privacy settings, each showing its real state, Partly when another tool set part of it, and Undo"></td>
<td><img src="docs/screenshots/phone.png" alt="Phone page: QR code, send to your phone, screen on your phone, speaker and mic"></td>
</tr>
<tr>
<td><img src="docs/screenshots/boost.png" alt="Game profiles page"></td>
<td><img src="docs/screenshots/network.png" alt="Network page with speed test and game-server ping"></td>
</tr>
</table>

## Games with anti-cheat

Deck never injects into games. It can draw a separate overlay window or use RivaTuner. Whether you see an overlay depends on the game, display mode and anti-cheat policy. For example, [Bungie lists incompatible overlays for Destiny 2](https://help.bungie.net/hc/en-us/articles/360049199891-Destiny-2-PC-and-Third-Party-Application-Feature-Compatibility). A working frame counter does not guarantee an overlay can appear.

Deck uses Windows hotkeys and WinEvent for window snapping. The controller overlay uses SDL and reads keyboard and mouse input through Windows Raw Input only when selected. The phone mic uses VB-CABLE. Some hardware features depend on optional drivers. Deck pauses PawnIO access for FACEIT and hands fan control back to the BIOS.

## Hardware support

- **Fans:** Nuvoton NCT668x / NCT679x and ITE Super I/O chips (most MSI, ASUS, Gigabyte and ASRock boards), HP laptop fans. Chips that haven't been verified are monitor-only.
- **GPU tuning:** NVIDIA (NVML + NvAPI). AMD and Intel GPUs show sensors only.
- **CPU tuning:** any CPU for power-plan profiles; power limits and the clock lock on Intel; turbo ratios on unlocked Intel CPUs.
- **Mouse lighting:** Logitech mice with colour-effect lighting (off or one colour).
- Pages hide themselves when the PC has nothing for them.

> **Use hardware tuning and Advanced tweaks at your own risk.** Overclocking, undervolting and changing fan behaviour can make a PC unstable or run hot, and some Windows tweaks turn off features you may miss. Deck has guards (crash guard, heat guard, fans released to the BIOS on quit, exact undo and a restore point for tweaks) but can't protect against every setting.

## Credits

- Built with [Tauri](https://tauri.app).
- Fan and sensor access through the signed [PawnIO](https://github.com/namazso/PawnIO) driver and [PawnIO.Modules](https://github.com/namazso/PawnIO.Modules).
- Tweak recipes and the built-in app list from [Win11Debloat](https://github.com/Raphire/Win11Debloat) and Chris Titus Tech's [WinUtil](https://github.com/ChrisTitusTech/winutil) (MIT).
- Profile icons from [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons).
- In-game overlay drawn by [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/). The phone mic plays through VB-Audio's [VB-CABLE](https://vb-audio.com/Cable/) (not included; Deck opens VB-Audio's own setup). Remote desktop by [RustDesk](https://rustdesk.com), away-from-home by [Tailscale](https://tailscale.com).

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for licences. Deck is not affiliated with MSI, NVIDIA, Guru3D, Microsoft or VB-Audio.

## License

[MIT](LICENSE) © 2026 Mohammad Fakih
